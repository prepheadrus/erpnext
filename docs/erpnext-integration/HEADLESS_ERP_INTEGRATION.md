# ERPNext ve Frappe Başsız (Headless) ERP Entegrasyon Kılavuzu

Bu belge, ERPNext ve Frappe altyapısının Omnicore gibi harici bir Node.js (NestJS/Next.js) tabanlı sistem ile "Headless ERP" (Arka Plan Finans ve Stok Motoru) olarak nasıl entegre edileceğini detaylandırır. Sistemler arasında REST API haberleşmesi, olay güdümlü mimari (Event-Driven/Webhooks) ve ön yüz birleşimi (iFrame/SSO) olmak üzere üç temel entegrasyon yöntemi ele alınmaktadır.

---

## 1. REST API Entegrasyonu (Buying Modülü)

ERPNext'in standart `/api/resource/` uç noktalarını kullanarak dış bir sistemden (Omnicore) sırasıyla **Supplier (Tedarikçi)**, **Purchase Order (Alım Siparişi)** ve **Purchase Receipt (Mal Kabul)** oluşturma süreçleri aşağıda detaylandırılmıştır.

### 1.1 Backend-to-Backend Kimlik Doğrulama (Authentication)
NestJS (Omnicore) uygulamasının ERPNext API'lerine erişebilmesi için en güvenli ve standart yöntem **API Key** ve **API Secret** kullanmaktır. Frappe'de bir kullanıcı için bu anahtarlar üretildikten sonra, her HTTP isteğinin başlığında (Header) şu şekilde gönderilmelidir:

```http
Authorization: token <API_KEY>:<API_SECRET>
Accept: application/json
Content-Type: application/json
```

### 1.2 Supplier (Tedarikçi) Oluşturma
Yeni bir tedarikçi kaydı açmak için `/api/resource/Supplier` uç noktasına POST isteği atılır.

**Endpoint:** `POST /api/resource/Supplier`

**Örnek Payload:**
```json
{
  "supplier_name": "Tech Corp Electronics",
  "supplier_group": "Hardware",
  "supplier_type": "Company",
  "email_id": "contact@techcorp.com",
  "mobile_no": "+905551234567",
  "tax_id": "1234567890",
  "currency": "TRY",
  "payment_terms": "30 Gün Net",
  "custom_omnicore_supplier_id": "SUP-99812" // Omnicore'daki karşılığı
}
```

### 1.3 Purchase Order (Alım Siparişi) Oluşturma
Tedarikçi oluşturulduktan sonra alım siparişi açılır. Burada satırlar (items), vergiler ve kargo bedelleri gibi detaylar `items` ve `taxes` tablolarında belirtilir.

**Endpoint:** `POST /api/resource/Purchase Order`

**Örnek Payload:**
```json
{
  "supplier": "Tech Corp Electronics",
  "transaction_date": "2023-10-25",
  "schedule_date": "2023-11-01",
  "currency": "TRY",
  "conversion_rate": 1.0,
  "buying_price_list": "Standard Buying",
  "set_warehouse": "Merkez Depo - TC", // Girecek depo (Company abbreviation ile)
  "custom_omnicore_po_ref": "PO-OMNI-2023-1001",
  "items": [
    {
      "item_code": "LAPTOP-001",
      "qty": 50,
      "uom": "Nos",
      "rate": 15000.00,
      "expected_delivery_date": "2023-11-01",
      "cost_center": "Ana Merkez - TC"
    },
    {
      "item_code": "MOUSE-002",
      "qty": 100,
      "uom": "Nos",
      "rate": 300.00,
      "expected_delivery_date": "2023-11-01",
      "cost_center": "Ana Merkez - TC"
    }
  ],
  "taxes_and_charges": "Yurtiçi Alım Vergileri - TC",
  "taxes": [
    {
      "charge_type": "On Net Total",
      "account_head": "191 İndirilecek KDV - TC",
      "description": "KDV %20",
      "rate": 20.0
    },
    {
      "charge_type": "Actual",
      "account_head": "760 Pazarlama Giderleri - TC",
      "description": "Kargo ve Taşıma Bedeli",
      "tax_amount": 500.0
    }
  ]
}
```
*Not: ERPNext'te bir evrak oluşturulduğunda varsayılan olarak "Taslak" (Draft - `docstatus: 0`) durumundadır. Sisteme işlenmesi (Submit - `docstatus: 1`) için ek bir API çağrısı veya payload içinde aksiyon parametresi gerekebilir.*

### 1.4 Purchase Receipt (Mal Kabul) Oluşturma
Alım Siparişi (Purchase Order) üzerinden malzemeler depoya ulaştığında Mal Kabul (Purchase Receipt) belgesi kesilir. Stok artışı ve 'Hareketli Ortalama Maliyet' (Moving Average Cost) hesaplaması bu belge onaylandığında (Submit) gerçekleşir.

**Endpoint:** `POST /api/resource/Purchase Receipt`

**Örnek Payload:**
```json
{
  "supplier": "Tech Corp Electronics",
  "posting_date": "2023-11-01",
  "posting_time": "10:30:00",
  "currency": "TRY",
  "buying_price_list": "Standard Buying",
  "custom_omnicore_receipt_ref": "RCV-OMNI-0055",
  "items": [
    {
      "item_code": "LAPTOP-001",
      "qty": 50,
      "uom": "Nos",
      "rate": 15000.00,
      "warehouse": "Merkez Depo - TC",
      "purchase_order": "PUR-ORD-2023-0001", // Referans verilen PO adı
      "purchase_order_item": "d3b0c3a1b2", // PO içindeki spesifik satır ID'si
      "cost_center": "Ana Merkez - TC"
    }
  ],
  "docstatus": 1 // (Eğer API izin veriyorsa, aksi takdirde taslak olarak oluşturulup ayrıca submit edilir)
}
```

---

## 2. Webhook ve Olay Tetikleyicileri (Frappe Hooks)

Stok miktarı veya 'Hareketli Ortalama Maliyet' değiştiğinde dış sisteme (Omnicore) anında bildirim göndermek için **Code-First** bir yaklaşım benimsenmelidir. UI üzerinden tanımlanan Webhook'lar CI/CD süreçlerine uymadığından, bu entegrasyon ERPNext Custom App içerisindeki `hooks.py` dosyası üzerinden yapılmalıdır.

### 2.1 Hooks.py Konfigürasyonu
Uygulamanızın `hooks.py` dosyasına, hedef `DocType` üzerindeki olayları (events) dinleyecek tanımlamalar eklenmelidir. Maliyet ve stok hareketleri temel olarak `Stock Ledger Entry` (veya `Bin`) oluşturulduğunda değişir.

```python
# app_name/hooks.py

doc_events = {
    "Stock Ledger Entry": {
        "on_submit": "app_name.integrations.omnicore_webhook.sync_stock_and_valuation"
    },
    # Alternatif olarak direkt Item veya Bin seviyesindeki güncellemeler de dinlenebilir
    # "Bin": {
    #     "on_update": "app_name.integrations.omnicore_webhook.sync_bin_updates"
    # }
}
```

### 2.2 Arka Plan İşleyici (Server Script / Python Modülü)
Olay tetiklendiğinde çalışacak Python metodu, işlemi senkron (HTTP isteğinin içinde bekleyerek) veya asenkron (arka planda) gerçekleştirebilir. Performans açısından dış sistem çağrılarının asenkron arka plan görevleri (Background Jobs) olarak kuyruğa (Redis Queue / frappe.enqueue) atılması en iyi uygulamadır (Best Practice).

```python
# app_name/integrations/omnicore_webhook.py
import frappe
import requests
import json

def sync_stock_and_valuation(doc, method):
    """
    Stock Ledger Entry onaylandığında çalışır.
    Bu aşamada DocType üzerindeki yeni maliyet ve miktar verilerini alır.
    """
    # Enqueue kullanarak asenkron olarak webhook gönderimi
    frappe.enqueue(
        'app_name.integrations.omnicore_webhook.send_webhook_to_omnicore',
        item_code=doc.item_code,
        warehouse=doc.warehouse,
        qty_after_transaction=doc.qty_after_transaction,
        valuation_rate=doc.valuation_rate,
        queue='short'
    )

def send_webhook_to_omnicore(item_code, warehouse, qty_after_transaction, valuation_rate):
    """
    Gerçek HTTP POST işlemini yapan arka plan görevi.
    """
    webhook_url = "https://api.omnicore.example.com/webhooks/erpnext/stock-update"
    headers = {
        "Content-Type": "application/json",
        "X-ERPNext-Signature": "secret_signature_here" # Güvenlik için
    }

    payload = {
        "event": "stock_valuation_update",
        "data": {
            "item_code": item_code,
            "warehouse": warehouse,
            "moving_average_cost": valuation_rate,
            "available_qty": qty_after_transaction,
            "timestamp": frappe.utils.now()
        }
    }

    try:
        response = requests.post(webhook_url, headers=headers, data=json.dumps(payload), timeout=5)
        response.raise_for_status()
    except Exception as e:
        frappe.log_error(f"Omnicore Webhook Error: {str(e)}", "Omnicore Integration")
```

---

## 3. iFrame ve SSO (Kusursuz Arayüz Birleşimi)

Omnicore'un Next.js/React arayüzünde ERPNext formlarını (örneğin General Ledger raporu) bir `<iframe>` içinde gömmek, kullanıcıya iki farklı sistem kullanıyormuş hissi vermemek adına kritiktir.

### 3.1 X-Frame-Options Kısıtlamalarını Kaldırma
Frappe, güvenlik nedeniyle varsayılan olarak `X-Frame-Options: SAMEORIGIN` başlığı gönderir. ERPNext sayfalarının Omnicore domaini altındaki bir iFrame'de çalışabilmesi için Frappe site yapılandırmasında buna izin verilmelidir.

**`site_config.json` Ayarı:**
İlgili sitenin (örn: `sites/erp.example.com/site_config.json`) içerisine aşağıdaki ayar eklenmelidir:

```json
{
  ...
  "allow_cors": "https://omnicore.example.com",
  "x_frame_options": "ALLOW-FROM https://omnicore.example.com"
}
```
*Not: Frappe/Werkzeug'in bazı sürümlerinde modern tarayıcılar için Content-Security-Policy (CSP) `frame-ancestors` ayarı da gerekebilir. Bu durumda Nginx yapılandırması üzerinden özel Header eklenmesi (Örn: `add_header Content-Security-Policy "frame-ancestors 'self' https://omnicore.example.com";`) en etkili çözümdür.*

### 3.2 Dış Arayüz İçin Single Sign-On (SSO) ve Token Tabanlı Oturum Açma
Kullanıcının Omnicore arayüzüne giriş yaptıktan sonra ERPNext iFrame'lerinde tekrar şifre girmesini engellemek için **Pürüzsüz Token Tabanlı Giriş (Seamless Token Login)** mekanizması kurulmalıdır.

#### Yaklaşım: Custom Login API & Auto-Login Script (Cookie-Based)

iFrame'in doğası gereği, Frappe arayüzünün çalışması için tarayıcıda `sid` (Session ID) çerezinin (cookie) bulunması gerekir. Sadece Authorization header'ında JWT veya API Key göndermek ERPNext'in UI sayfalarını (Desk) yüklemek için yeterli değildir.

**Adım Adım SSO Akışı:**

1. **Omnicore Backend İstemi:**
   Kullanıcı Omnicore'da login olduğunda, Omnicore Backend'i kendi elindeki yüksek yetkili "Master API Key/Secret" ile ERPNext'e özel bir Custom API çağrısı yapar.

2. **Frappe Custom Endpoint (SSO Token Üretimi):**
   ERPNext'te özel bir uç nokta (`whitelist` edilmiş bir metod) bulunur. Bu metod, ilgili kullanıcının `email` adresini alır, o kullanıcı adına Frappe altyapısında geçici bir oturum oluşturur ve benzersiz bir defalık "Login Token" döner.

   ```python
   # app_name/api/sso.py
   import frappe

   @frappe.whitelist(allow_guest=True)
   def generate_sso_token(user_email):
       # Bu metodun çağrılması mutlaka yetkilendirme gerektirmeli
       # (Örn: Omnicore Backend'in IP kısıtlaması veya Master Key kontrolü ile)
       # ... güvenlik kontrolleri ...

       login_manager = frappe.auth.LoginManager()
       login_manager.login_as(user_email)

       # Frappe kullanıcının oturumunu açar ve bir sid (Session ID) üretir.
       session_id = frappe.session.sid

       return {"status": "success", "session_id": session_id}
   ```

3. **Frontend (Next.js) Entegrasyonu:**
   Omnicore Backend'inden `session_id`'yi alan Next.js uygulaması, iFrame'i yüklemeden önce tarayıcıya bu çerezi (cookie) set eder.
   Ancak cross-domain (Farklı Domain) çerez sorunlarını (Third-Party Cookie engellemeleri) aşmak için en sağlam yol, iFrame'in `src` adresine bir "Auto-Login" sayfasına gitmesini sağlamaktır.

   **Örnek Next.js iFrame Render:**
   ```jsx
   // session_id API'den alınmış farz edelim
   const erpNextAutoLoginUrl = `https://erp.example.com/api/method/app_name.api.sso.auto_login?sid=${session_id}&redirect_to=/app/general-ledger`;

   return (
       <iframe
           src={erpNextAutoLoginUrl}
           width="100%"
           height="800px"
           frameBorder="0"
       />
   );
   ```

4. **Frappe Auto-Login Yönlendirmesi:**
   Frappe'deki `auto_login` metodu, URL'den gelen `sid` parametresini okur, yanıt başlığında (Set-Cookie) bu `sid` değerini domain'e yazar ve `redirect_to` adresine yönlendirme yapar.

   ```python
   # app_name/api/sso.py
   @frappe.whitelist(allow_guest=True)
   def auto_login(sid, redirect_to='/app'):
       frappe.local.response['type'] = 'redirect'
       frappe.local.response['location'] = redirect_to
       # Çerezi aynı site (SameSite) politikasını dikkate alarak oluştur
       frappe.local.cookie_manager.set_cookie("sid", sid, samesite="None", secure=True)
   ```

Bu yöntemle, iFrame yüklendiğinde kullanıcı arkaplanda şeffaf bir şekilde Frappe sistemine giriş yapmış olur ve doğrudan `General Ledger` gibi hedef rapor ekranlarına erişir.

---
*Bu doküman Omnicore mimari standartları doğrultusunda hazırlanmıştır. ERPNext sadece arka plan veri ve süreç yönetimi odaklı kullanılacak, dış entegrasyonlar kesin olarak kod öncelikli (code-first) bir yaklaşımla sağlanacaktır.*
