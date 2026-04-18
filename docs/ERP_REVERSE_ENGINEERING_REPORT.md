# ERPNext Reverse Engineering Report for Omnicore

## 1. Veri Modeli Çevirisi (DocType to Prisma)

ERPNext'teki `Purchase Order`, `Purchase Receipt` ve `Stock Ledger Entry` (SLE) DocType JSON şemaları incelenmiş ve Omnicore'un Prisma tabanlı Event-Sourcing (CQRS) mimarisi için gerekli alanlar analiz edilmiştir.

### 1.1 ERPNext Kritik Alanları

*   **Purchase Order (PO) & PO Item:**
    *   `supplier`, `grand_total`, `net_total`, `status`
    *   `item_code`, `qty`, `rate`, `amount`, `stock_qty`
*   **Purchase Receipt (PR) & PR Item:**
    *   `supplier`, `is_return`, `status`, `grand_total`, `net_total`
    *   `item_code`, `qty`, `stock_qty`, `received_qty`, `rate`, `amount`, `valuation_rate`, `warehouse`
*   **Stock Ledger Entry (SLE):**
    *   `item_code`, `warehouse`, `posting_date`, `posting_time`
    *   `actual_qty` (Değişen miktar)
    *   `incoming_rate`, `outgoing_rate`, `valuation_rate` (Değerleme oranı / Birim Maliyet)
    *   `stock_value` (Bakiye Stok Değeri), `stock_value_difference` (Stok değerindeki değişim)
    *   `voucher_type`, `voucher_no`, `is_cancelled`

### 1.2 Omnicore Prisma Şeması Tasarımı (Öneri)

Aşağıdaki şema, ERPNext'in hareket mantığını Event-Sourcing prensipleri (Append-Only) ve anlık görüntü (Read-Model) ile Prisma'ya taşımak için hazırlanmıştır.

```prisma
// Command Read-Model (Anlık Görüntü - Snapshot)
model ProductVariant {
  id             String          @id @default(uuid())
  sku            String          @unique
  stockQty       Decimal         @default(0.0)
  valuationRate  Decimal         @default(0.0) // Moving Average Cost
  stockValue     Decimal         @default(0.0) // stockQty * valuationRate
  movements      StockMovement[]
}

// Event-Sourcing Append-Only Tablo (Stock Ledger Entry karşılığı)
model StockMovement {
  id               String   @id @default(uuid())
  productVariantId String
  warehouseId      String

  postingDate      DateTime @default(now())

  // Voucher / Referans Bilgileri
  voucherType      String   // Örn: "PURCHASE_RECEIPT", "LANDED_COST"
  voucherId        String

  // Miktar
  actualQty        Decimal  // Pozitif (Giriş) veya Negatif (Çıkış/İade)
  qtyAfterTx       Decimal  // O anki hesaplanan stok

  // Maliyet (Hareketli Ortalama)
  incomingRate     Decimal  @default(0.0)
  outgoingRate     Decimal  @default(0.0)
  valuationRate    Decimal  @default(0.0) // İşlem sonrası birim maliyet
  stockValueDiff   Decimal  // actualQty * (incomingRate veya outgoingRate)

  isCancelled      Boolean  @default(false)
  isCompensating   Boolean  @default(false) // Geriye dönük düzeltme logu mu?

  productVariant   ProductVariant @relation(fields: [productVariantId], references: [id])
}
```

---

## 2. İş Mantığı ve CQRS (Python Controller to NestJS)

ERPNext'te bir "Purchase Receipt" onaylandığında (Submit), `on_submit` eventi tetiklenir ve sırasıyla `update_stock_ledger`, `make_sl_entries` ve geçmişe dönük bir kayıt ise `repost_future_sle` fonksiyonları çalışır.

### 2.1 ERPNext'in "Moving Average Cost" (Hareketli Ortalama Maliyet) Hesaplaması

ERPNext'te stok değerlemesi şu formüle dayanır (`stock_ledger.py` -> `get_moving_average_values`):

*   **Giriş (Purchase Receipt):**
    `Yeni Stok Değeri = (Mevcut Miktar * Mevcut Maliyet) + (Gelen Miktar * Gelen Birim Fiyatı)`
    `Yeni Birim Maliyet (Valuation Rate) = Yeni Stok Değeri / Yeni Toplam Miktar`

*   **Negatif Stok Durumu:**
    Eğer mevcut miktar `0` veya negatif ise, sistem önceki maliyeti sıfırlar ve `valuation_rate` olarak doğrudan `incoming_rate` (gelen malın fiyatı) kullanır.

*   **Geçmişe Dönük (Backdated) Fatura ve Yeniden Hesaplama:**
    Eğer geçmiş bir tarihe fiş girilirse, ERPNext saf bir event-replay yapmak yerine o tarihten sonraki tüm işlemleri bulur (`get_future_entries_to_fix`) ve sırayla her biri için Moving Average Cost'u baştan hesaplar (`repost_current_voucher`).

### 2.2 Omnicore NestJS CQRS Adaptasyonu

Bunu Omnicore'un Prisma `$transaction` yapısına uyarlamak için şu adımları izlemeliyiz:

1.  **Command (SubmitPurchaseReceiptCommand):** NestJS tarafında bir `PurchaseReceipt` geldiğinde bir Command oluşturulur.
2.  **Handler (Prisma $transaction):**
    *   `ProductVariant` tablosu `FOR UPDATE` (Row Level Lock) ile kitlenir.
    *   Standart Giriş: `actualQty` ve `incomingRate` (satır fiyatı + varsa dağıtılmış masraflar) baz alınarak yeni `valuationRate` hesaplanır.
    *   `StockMovement` tablosuna append-only yeni kayıt (`actualQty`, `valuationRate` vs.) atılır.
    *   `ProductVariant` tablosundaki (Read-Model) `stockQty` ve `valuationRate` güncellenir.
3.  **Geriye Dönük (Backdated) İşlem Algoritması:**
    Sistemi yormamak adına, geçmişe dönük bir kayıt veya İade/Landed Cost geldiğinde:
    *   Etkilenen ürünler için o tarihten sonraki tüm `StockMovement` kayıtları çekilir.
    *   Tüm hesaplamalar bellek (memory) üzerinde hızlıca tekrar yapılır.
    *   Mevcut Read-Model'i ve geçmiş `StockMovement` kayıtlarındaki `valuationRate`'leri güncellemek yerine, aradaki maliyet sapmasını (Delta) dengelemek için tek bir **"Compensating Event"** (Düzeltici Kayıt) `StockMovement` tablosuna eklenir (Örn: `voucherType: "COST_ADJUSTMENT"`).
    *   `ProductVariant`'ın `valuationRate` ve `stockValue` alanları bu Delta'ya göre $transaction içinde güncellenir.

---

## 3. Edge Cases (Uç Durumlar ve Hata Yönetimi)

### 3.1 Purchase Return (İade)
ERPNext, iade işlemlerini `is_return = 1` bayrağı ile negatif miktarlı (qty) bir fiş gibi işler. Ancak iade edilen ürünün maliyeti, çıkış yapılan anın maliyeti (valuation_rate) üzerinden veya referans faturadaki (incoming_rate) fiyattan düşülür.

*   **Zod/DTO Kuralı:** İade faturası girilirken muhakkak bir `reference_purchase_receipt_id` zorunlu tutulmalıdır. İade edilen miktar, referans faturadaki orijinal miktarı (received_qty) aşamaz.

### 3.2 Landed Cost Voucher (İlave Maliyetler / KDV / Nakliye)
Landed Cost, gümrük, nakliye vb. ek masrafları faturadaki ürünlere dağıtır. ERPNext `landed_cost_voucher.py` dosyasında `distribute_charges_based_on` (Miktara göre, Tutara göre vs.) seçeneğiyle bu masrafları dağıtır. İşlem onaylandığında, orijinal Purchase Receipt'in stok kayıtları iptal edilir (`docstatus = 2`) ve yeni maliyetlerle tekrar oluşturulur (`update_stock_ledger` via `via_landed_cost_voucher=True`).

*   **Zod/DTO Kuralı 1:** Masraflar `Tutar` (Amount) bazında dağıtılacaksa, faturadaki toplam tutar sıfır (0) olamaz. Toplam tutar 0 ise sistem hata fırlatmalıdır.
*   **Zod/DTO Kuralı 2:** Landed Cost, ancak "Tamamlanmış" (Submitted) ve Stok Etkisi olan fişlere uygulanabilir.

**Omnicore Çözümü:** İptal ve Yeniden Yazma yerine; Landed Cost sisteme girildiğinde, ek masraf (Delta Cost), o ürünlerin mevcut maliyetine **Cost Adjustment (Maliyet Düzeltmesi)** olarak eklenecek bir Compensating Event yaratılarak `ProductVariant` Read-Model'ine yansıtılmalıdır.