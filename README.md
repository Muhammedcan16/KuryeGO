# KuryeGO — Sistem, Güvenlik ve Pazarlama Analizi

> **Şehrin hızına KuryeGO yetişir.**
> Restoran / mağaza gibi işletmeleri, bölgedeki bağımsız kuryelerle tek bir akışta buluşturan teslimat platformu.
> Canlı site: [kuryego.net](https://www.kuryego.net/)

> [!IMPORTANT]
> **Bu depo kaynak kod içermez.** Canlıda çalışan ürünün riske girmemesi için yalnızca *dokümantasyon* ve *görseller* burada tutulur.
> Aşağıdaki teknik bölümler kodun nasıl çalıştığını **kavramsal / teorik** düzeyde anlatır. Anahtar, şifre, sunucu yolu, IP gibi hiçbir gizli bilgi paylaşılmamıştır.

> [!NOTE]
> **Görseller hakkında:** Vitrin sitesi görselleri canlı siteden alınmıştır (herkese açık sayfa).
> **Panel görselleri (işyeri / kurye / yönetici) canlı sistemden değil**, kodun izole bir kopyası ve **tamamen uydurma demo veriyle** üretilmiştir. Gerçek müşteri, kurye veya sipariş verisi içermez.

---

## İçindekiler

1. [Ürün özeti](#1-ürün-özeti)
2. [Ekran görüntüleri](#2-ekran-görüntüleri)
3. [Mimari](#3-mimari)
4. [Roller ve iş akışı](#4-roller-ve-iş-akışı)
5. [Veri modeli](#5-veri-modeli)
6. [Ücretlendirme ve muhasebe mantığı](#6-ücretlendirme-ve-muhasebe-mantığı)
7. [Güvenlik](#7-güvenlik)
8. [Mobil API](#8-mobil-api)
9. [Bildirimler ve gerçek zamanlılık](#9-bildirimler-ve-gerçek-zamanlılık)
10. [Operasyon: dağıtım ve yedekleme](#10-operasyon-dağıtım-ve-yedekleme)
11. [Pazarlama analizi](#11-pazarlama-analizi)
12. [Teknik gözlemler ve geliştirme önerileri](#12-teknik-gözlemler-ve-geliştirme-önerileri)
13. [Yayın güvenliği kuralları](#13-yayın-güvenliği-kuralları)

---

## 1. Ürün özeti

| | |
|---|---|
| **Problem** | Küçük/orta işletmelerin kendi kuryesi yok; paket servis için güvenilir, esnek kurye bulmak zor. Kuryeler ise düzenli iş akışı arıyor. |
| **Çözüm** | İşletme panelden/mobilden talep açar → talep **açık havuza** düşer → müsait kurye üstlenir → canlı takip → teslim ve kayıtlı muhasebe. |
| **Kullanıcılar** | **İşletme** (talep açar), **Kurye** (talep üstlenir), **Yönetici** (onay, tarife, tahsilat/ödeme). |
| **Kanallar** | Web panelleri (3 rol) + mobil uygulama (işletme + kurye, iOS/Android) + vitrin sitesi. |
| **Gelir modeli** | İşletmeden *talep başı × paket adedi* ücret tahsil edilir; kuryeye ayrı bir *teslim başı* tarife ödenir. Aradaki fark platform marjıdır. |
| **Ölçek** | ~150 PHP dosyası, ~24 bin satır PHP; 3 panel + REST API. |

**Temel değer önerisi:** işletme için hızlı kurye ve şeffaf kayıt, kurye için düzenli iş ve net kazanç ekranı, yönetici için tek ekranda operasyon + muhasebe.

---

## 2. Ekran görüntüleri

### 2.1 Vitrin sitesi (canlı)

| Masaüstü – hero | Mobil |
|---|---|
| ![Vitrin hero](docs/images/01-vitrin-hero.png) | ![Vitrin mobil](docs/images/03-vitrin-mobil.png) |

<details>
<summary>Tüm vitrin sayfası</summary>

![Vitrin tam sayfa](docs/images/02-vitrin-tam-sayfa.png)

</details>

### 2.2 Giriş

![Giriş ekranı](docs/images/04-giris-ekrani.png)

### 2.3 İşletme paneli *(demo veri)*

| Gösterge paneli | Kurye çağır (sipariş formu) |
|---|---|
| ![İşletme panel](docs/images/10-isyeri-panel.png) | ![Kurye çağır](docs/images/11-isyeri-kurye-cagir.png) |

| Teslimat listesi | Muhasebe |
|---|---|
| ![Teslimatlar](docs/images/12-isyeri-teslimatlar.png) | ![İşletme muhasebe](docs/images/13-isyeri-muhasebe.png) |

| İletişim (kurye + yönetim sohbeti) | Ayarlar |
|---|---|
| ![İletişim](docs/images/14-isyeri-iletisim.png) | ![Ayarlar](docs/images/15-isyeri-ayarlar.png) |

### 2.4 Kurye paneli *(demo veri)*

| Gösterge paneli | Teslimat / havuz |
|---|---|
| ![Kurye panel](docs/images/20-kurye-panel.png) | ![Kurye teslimat](docs/images/21-kurye-havuz.png) |

| Kazanç | İletişim |
|---|---|
| ![Kurye kazanç](docs/images/23-kurye-kazanc.png) | ![Kurye iletişim](docs/images/24-kurye-iletisim.png) |

### 2.5 Yönetim paneli *(demo veri)*

| Giriş | Gösterge paneli |
|---|---|
| ![Admin giriş](docs/images/30-admin-giris.png) | ![Admin dashboard](docs/images/31-admin-dashboard.png) |

| Siparişler | Muhasebe – sipariş takibi |
|---|---|
| ![Siparişler](docs/images/32-admin-siparisler.png) | ![Muhasebe](docs/images/35-admin-muhasebe.png) |

| İşyerleri | Kuryeler |
|---|---|
| ![İşyerleri](docs/images/33-admin-isyerleri.png) | ![Kuryeler](docs/images/34-admin-kuryeler.png) |

| İletişim | Duyuru | Yedekleme |
|---|---|---|
| ![İletişim](docs/images/36-admin-iletisim.png) | ![Duyuru](docs/images/37-admin-duyuru.png) | ![Yedekleme](docs/images/38-admin-yedekleme.png) |

---

## 3. Mimari

### 3.1 Teknoloji

| Katman | Seçim |
|---|---|
| Dil / çalışma zamanı | **PHP 8.2+** (`strict_types`), sunucu tarafı render |
| Veritabanı | **MySQL / MariaDB**, InnoDB, `utf8mb4`, PDO + hazır ifadeler (prepared statements) |
| Ön yüz | Sunucu şablonları + vanilla JS + özel CSS (framework yok) |
| Harita / adres | Leaflet tabanlı harita, OpenStreetMap **Nominatim** ile geocode, yerel Türkiye il/ilçe/mahalle veri seti |
| Push | **Web Push (VAPID)** panel için, **Firebase Cloud Messaging (HTTP v1)** mobil için |
| Bağımlılık | Yalnızca `minishlink/web-push` (Composer) |
| Web sunucu | Apache (`.htaccess`) ve Nginx (`deny` include) desteği |

### 3.2 Mantıksal yapı

```mermaid
flowchart LR
  subgraph Clients
    W[Vitrin sitesi]
    BP[İşletme paneli]
    CP[Kurye paneli]
    AP[Yönetim paneli]
    M[Mobil uygulama<br/>işletme + kurye]
  end

  subgraph Backend[PHP uygulaması]
    AUTH[Oturum / Bearer kimlik doğrulama]
    SVC[Teslimat servisi<br/>durum makinesi]
    ACC[Muhasebe motoru<br/>tarife · tahsil · ödeme]
    PUSH[Bildirim<br/>Web Push + FCM]
    API[REST API v1]
  end

  DB[(MySQL)]
  OSM[(Nominatim)]
  FCM[(Firebase FCM)]

  W --> AUTH
  BP --> AUTH
  CP --> AUTH
  AP --> AUTH
  M --> API
  API --> SVC
  AUTH --> SVC
  SVC --> DB
  ACC --> DB
  SVC --> PUSH
  PUSH --> FCM
  SVC --> OSM
```

### 3.3 Klasör düzeni (kavramsal)

| Alan | Sorumluluk |
|---|---|
| `index.php` + `style/` | Vitrin sitesi, ortak CSS/JS |
| `auth/` | Ortak giriş/çıkış, push abonelikleri |
| `isyeri/`, `kurye/`, `admin/` | Üç ayrı panel; her birinde kendi `_init` (oturum + yetki) ve `_layout` |
| `api/v1/` | Mobil için REST uçları (JSON) |
| `includes/` | İş mantığı: kimlik, hız sınırı, ücret, kısmi tahsilat, iptal politikası, push, yedek, geocode |
| `database/` | Şema + sıralı migration dosyaları |
| `config/` | Ortam ayarları (örnek dosyalar repoda, gerçek dosyalar **git dışı**) |
| `belgeler/` | Gizlilik, KVKK, çerez, kullanım koşulları |
| `scripts/` | CLI yedekleme, adres veri üretimi/doğrulama |
| `deploy/` | Canlı kurulum notları ve Nginx koruma kuralları |

### 3.4 Yönetim/panel izolasyonu

Yapılandırmayla **panel** ve **admin** için ayrı public origin (alt alan) tanımlanabilir (ör. `panel.` ve `admin.`). Böylece yönetici çerezleri ile kullanıcı çerezleri aynı host'ta karışmaz; admin sayfası yanlış host'tan açılırsa kanonik admin adresine yönlendirilir.

### 3.5 Çoklu sekme oturumu

Her tarayıcı sekmesi için rastgele bir **çalışma alanı (`ws`)** üretilir (16–64 hex). Oturum adı bu kimlikten türetilir; böylece aynı tarayıcıda **işletme, kurye ve admin aynı anda** farklı sekmelerde açık kalabilir (demo/test ve operasyon için pratik).

---

## 4. Roller ve iş akışı

### 4.1 Hesap yaşam döngüsü

```mermaid
stateDiagram-v2
  [*] --> pending: Kayıt (işletme / kurye)
  pending --> active: Yönetici onayı
  pending --> [*]: Reddedildi / silindi
  active --> suspended: Yönetici askıya aldı
  suspended --> active: Yeniden etkinleştirme
```

- Sipariş açma, havuz görme, konum gönderme için hesap **`active`** olmalıdır.
- İşletme kaydı: unvan, VKN (10 hane), adres, yetkili bilgileri, telefon, logo.
- Kurye kaydı: ad, telefon, adres, e-posta, T.C. kimlik no, isteğe bağlı fotoğraf.

### 4.2 Teslimat durum makinesi

```mermaid
stateDiagram-v2
  [*] --> open: İşletme talep açar
  open --> assigned: Kurye üstlenir (claim)
  open --> cancelled: İşletme iptal eder
  assigned --> picked_up: Kurye paketi alır
  picked_up --> delivered: Teslim + ödeme yöntemi
  delivered --> [*]
  cancelled --> [*]
```

Kurallar:

- Kurye aynı anda **yalnızca bir** aktif iş (`assigned` / `picked_up`) tutabilir.
- **Claim** işlemi tek bir `UPDATE ... WHERE status='open' AND courier_id IS NULL` ile yapılır; iki kurye aynı talebi aynı anda almaya çalışırsa yalnızca biri `rowCount=1` döndürür, diğeri `409 GONE` alır. (Yarış durumuna karşı atomik koşullu güncelleme.)
- Her durum geçişi `delivery_request_events` tablosuna **olay kaydı** olarak yazılır (denetim izi).
- **Teslim** anında kurye müşterinin işletmeye nasıl ödediğini seçer: `nakit`, `iban`, `kredi_karti`. Bu alan yalnızca bilgi amaçlıdır; kurye ücreti ödeme yönteminden bağımsız olarak KuryeGO'dan ödenir.
- Paket adedi **1–3** arasındadır; ücret ve kazanç adetle çarpılır.

### 4.3 İptal politikası

- Yalnızca **açık (`open`)** talepler iptal edilebilir.
- Oluşturulmadan sonraki **180 saniye içinde iptal ücretsizdir**; sonrasında ücret alınır.
- Sonuç `cancel_fee_charged` (1 / 0) alanında saklanır; ücretsiz iptaller tahakkuktan **hariç** tutulur. Eski kayıtlar için olay notundan/zamandan bu bayrağı dolduran bir "backfill" mantığı vardır.

### 4.4 Adres ve atama

- Sipariş adresi: **il / ilçe / mahalle zorunlu**, cadde-sokak ve detay isteğe bağlı. Yerel bir Türkiye adres veri seti (81 il) bu seçimi besler.
- İşletme **tercih ettiği kuryeyi** işaretleyebilir (not olarak talebe yazılır).
- "Yakın kuryeler" haritası: kurye konumları ile işletme konumu arasındaki mesafe **Haversine** formülüyle (R = 6371 km) hesaplanır.
- Kurye konumu periyodik "ping" ile gönderilir ve `courier_locations` tablosunda **kurye başına tek satır** olarak güncellenir.

---

## 5. Veri modeli

```mermaid
erDiagram
  businesses ||--o{ delivery_requests : "açar"
  couriers  ||--o{ delivery_requests : "üstlenir"
  businesses ||--o{ business_request_fees : "tarife geçmişi"
  couriers  ||--o{ courier_delivery_earnings : "kazanç tarifesi geçmişi"
  couriers  ||--|| courier_locations : "son konum"
  delivery_requests ||--o{ delivery_request_events : "olay kaydı"
  delivery_requests ||--o| delivery_peer_chat_threads : "iş sohbeti"
  delivery_peer_chat_threads ||--o{ delivery_peer_chat_messages : ""
  admin_chat_threads ||--o{ admin_chat_messages : ""
  businesses ||--o{ admin_chat_threads : "yönetim sohbeti"
  couriers  ||--o{ admin_chat_threads : "yönetim sohbeti"
```

| Tablo | Amaç |
|---|---|
| `admins` | Yönetici hesapları (parola özeti) |
| `businesses`, `couriers` | Kullanıcılar; `status` = `pending` / `active` / `suspended` |
| `delivery_requests` | Teslimat; durum, adres, paket, ödeme yöntemi, **kısmi tahsil/ödeme tutarları**, iptal bayrağı |
| `delivery_request_events` | Durum geçiş kaydı (kim/ne zaman/not) |
| `business_request_fees` | İşletme başına **tarih bazlı** talep ücreti (TRY) |
| `courier_delivery_earnings` | Kurye başına **tarih bazlı** teslim başı kazanç (TRY) |
| `courier_locations` | Kurye son konumu |
| `delivery_peer_chat_*` | Sipariş bazlı işletme↔kurye sohbeti |
| `admin_chat_*` | Yönetici↔işletme/kurye sohbeti |
| `api_mobile_tokens` | Mobil Bearer token'ların **SHA-256 özeti** + son kullanma |
| `mobile_fcm_tokens`, `panel_web_push_subscriptions`, `panel_push_digest_state` | Bildirim altyapısı |
| `site_announcement` | Tek satırlık site duyurusu (otomatik kapanma zamanlı) |

Tasarım notları:

- Para birimi `DECIMAL(10–12, 2)` (kayan nokta kullanılmaz).
- Silme davranışı: işletme silinirse siparişleri de silinir (`CASCADE`); kurye silinirse sipariş kalır, `courier_id` boşalır (`SET NULL`).
- Şema, `CREATE IF NOT EXISTS` + sıralı **migration** dosyalarıyla evrilir (canlıyı bozmadan sütun ekleme).

---

## 6. Ücretlendirme ve muhasebe mantığı

### 6.1 İki taraflı tarife

```
İşletmeden tahakkuk  = talep anındaki işletme ücreti  × paket adedi
Kurye kazancı        = talep anındaki kurye tarifesi  × paket adedi
Platform marjı       = tahakkuk − kurye kazancı
```

- Tarifeler **geçmişli** tutulur (`effective_from`). Bir siparişe, **sipariş oluşturulduğu andaki** tarife uygulanır; ileride tarife değişse bile eski siparişlerin tutarı değişmez. Kurye kazancında, o tarihte geçerli tarife yoksa kurye için tanımlı en eski tarife yedek olarak kullanılır (tutarın yanlışlıkla 0 görünmesini önler).
- Ücretsiz iptal edilen talepler tahakkuka girmez.

### 6.2 Kısmi tahsilat / ödeme (FIFO)

Yönetici bir işletme veya kurye için bir **tutar** girer; sistem bu tutarı en eski bekleyen siparişten başlayarak (**FIFO**) uygular. Son siparişe kalan tutar **kısmi** yazılır (ör. "%50 ödendi").

- `business_fee_collected_try` / `courier_payout_paid_try` uygulanan tutarı tutar.
- `*_at` zaman damgası yalnızca kalan ≤ 0,01 TL olduğunda (tam kapanışta) dolar.
- İşlemler **veritabanı transaction'ı** içinde yapılır.
- İşaret kaldırma (geri alma) ve "Sil" aksiyonları yönetim ekranında bulunur.

### 6.3 Dönemsel raporlar

- Günlük / haftalık / aylık dönem seçimi; gelir (işletme tahsilatı), gider (kurye ödemesi), net kâr ve genel kâr kartları.
- Ödeme yöntemi dağılımı (nakit / IBAN / kredi kartı).
- **PDF** çıktıları: işletme tahakkuku, kurye ödemesi, dönem özeti.
- Her iki rol de kendi muhasebe/kazanç ekranını görür (işletme: dönem ücreti; kurye: bugün/hafta/ay, "admin size ödeyecek", "bu ay admin ödedi").

---

## 7. Güvenlik

### 7.1 Kimlik doğrulama ve oturum

| Kontrol | Uygulama |
|---|---|
| Parola saklama | `password_hash(PASSWORD_DEFAULT)` / `password_verify` — düz metin parola tutulmaz |
| Web oturumu | `HttpOnly`, `SameSite=Lax`, HTTPS'te `Secure` çerez; sunucu gc süresi 7 gün |
| Mobil oturum | 32 baytlık rastgele **Bearer token**; veritabanında yalnızca **SHA-256 özeti** saklanır; süreli; çıkışta silinir |
| Token okuma | `Authorization`, `X-Authorization`, `X-Access-Token`, `?access_token=` — bazı Apache/CGI kurulumlarında başlık düşmesine karşı çok kaynaklı okuma |
| Yetki | Her panel `_init` içinde rol kontrolü (`auth_require('isyeri'/'kurye'/'admin')`); hesap `active` değilse işlem yok |
| Çıkış koruması | Çıkış bağlantısı oturuma bağlı **logout token** ister (CSRF ile zorla çıkış engeli) |

### 7.2 Web uygulaması güvenliği

| Tehdit | Önlem |
|---|---|
| SQL enjeksiyonu | Tüm sorgular PDO **hazır ifade** ile |
| CSRF | Panel formlarında oturuma bağlı `csrf` token + `hash_equals`; admin için ayrı token |
| XSS | Çıktıda `htmlspecialchars`; **CSP** ile `script-src` yalnızca self + **nonce** (+ harita kütüphanesi CDN'i), `script-src-attr 'none'` (satır içi olay işleyiciler kapalı) |
| Clickjacking | `X-Frame-Options: SAMEORIGIN`, CSP `frame-ancestors 'self'` |
| MIME sniffing | `X-Content-Type-Options: nosniff` |
| Referrer | `strict-origin-when-cross-origin` |
| Tarayıcı izinleri | `Permissions-Policy`: kamera/mikrofon kapalı, konum yalnızca kendi sitesi |
| Taşıma | HTTPS algılandığında `Strict-Transport-Security` (yerel ortamda gönderilmez) |
| Yükleme | Dosya içeriği `exif_imagetype` / `getimagesize` / `finfo` ile **gerçek görsel türü** doğrulanır (jpg/png/webp); boyut sınırı 25 MB |
| Dizin listeleme | `Options -Indexes` |
| Hassas klasörler | `config/`, `includes/`, `database/`, `scripts/`, `storage/`, `data/` için Apache `.htaccess` ve Nginx `deny all` kuralları; yükleme klasörleri ve yedekler git dışı |
| Sırlar | Veritabanı, FCM, Web Push, yedek ve partner anahtarı dosyaları **`.gitignore`**'da; repoda yalnızca `*.example` şablonlar |

### 7.3 Kötüye kullanım / hız sınırlama

Dosya tabanlı hız sınırlayıcı (kovalar):

| Kova | Limit |
|---|---|
| Giriş (IP başına) | 15 dk'da 40 başarısız |
| Giriş (e-posta başına) | 15 dk'da 8 başarısız; başarılı girişte sıfırlanır |
| Kayıt | saatte 30 |
| Sipariş oluşturma (işletme) | saatte 80 |
| Konum gönderme (kurye) | saatte 300 |
| FCM token kaydı | saatte 40 |
| Partner API | saatte 30 |

Yerel geliştirme hostları (localhost, `.local`, `.test`) için özel muafiyet mantığı vardır.

### 7.4 API güvenliği

- Tüm yanıtlar `Cache-Control: no-store`.
- **CORS** yalnızca aynı host veya localhost kökenlerine izin verir (genel `*` değildir); `OPTIONS` → `204`.
- Tutarlı hata gövdesi: `{ ok:false, error, code }` ve anlamlı HTTP kodları (401/403/404/409/422/429/503).
- **Partner API** (`provision-business`): işletme hesabını sistem dışından açmak için ayrı bir anahtarla korunur; anahtar **≥ 32 karakter** değilse uç **kapalı** kalır (zayıf anahtarla çalışmaz), karşılaştırma `hash_equals` ile, hatalı denemeler hız sınırına sayılır.

### 7.5 Veri ve uyumluluk

- Gizlilik politikası, **KVKK aydınlatma metni**, çerez politikası ve kullanım koşulları sayfaları mevcuttur; vitrinde **çerez tercih paneli** (zorunlu / işlevsellik / analitik / pazarlama) bulunur.
- Zaman dilimi tüm sistemde `Europe/Istanbul` olarak sabittir (tahakkuk gün sınırlarının tutarlılığı için).
- Veritabanı **SQL + muhasebe CSV** olarak yedeklenebilir (bkz. [Bölüm 10](#10-operasyon-dağıtım-ve-yedekleme)).

---

## 8. Mobil API

Taban adres: `https://<alan-adı>/api/v1/` — 32 uç nokta, JSON, Bearer kimlik doğrulama.

| Grup | Uç noktalar (özet) |
|---|---|
| **Kimlik** | `auth/login`, `auth/register` (multipart), `auth/logout`, `me`, `sync`, `announcement` |
| **Adres** | `address/cities`, `address/city?id=` (ilçe + mahalle) |
| **İşletme** | `business/deliveries` (liste/detay/yeni), `delivery-cancel`, `couriers-nearby`, `courier-track`, `profile`, `accounting`, `logo` |
| **Kurye** | `courier/pool`, `courier/deliveries` (aktif/geçmiş/detay), `delivery-action` (claim · picked_up · delivered), `location`, `earnings`, `profile`, `photo` |
| **Push** | `push/fcm` (kaydet / sil) |
| **Sohbet** | `peer-chat/threads`, `peer-chat/messages`, `admin-chat/messages` |
| **Partner** | `partner/provision-business` |

Standart yanıt:

```json
{ "ok": true, "data": { } }
{ "ok": false, "error": "Açıklama", "code": "VALIDATION" }
```

`sync` ucu bir **sürüm değeri (`v`)** döner; istemci değer değişince listeleri yeniler (gereksiz tam yükleme yerine hafif kontrol).

---

## 9. Bildirimler ve gerçek zamanlılık

| Mekanizma | Kullanım |
|---|---|
| **Panel "pulse" yoklaması** | Panel arka planda hafif bir uç noktayı yoklar; sunucu rol bazında `MAX(updated_at/id)` parmak izi (`v`) hesaplar. Değişirse sayfa yeni olay olduğunu anlar (yeni çağrı, atama, teslim, mesaj) ve sesli uyarı çalar. |
| **Web Push (VAPID)** | Panel tarayıcı bildirimi (kurye: yeni çağrı; işletme: üstlenildi / teslim edildi). |
| **FCM (HTTP v1)** | Mobil bildirim: `pool_new`, `delivery_assigned`, `delivery_delivered` türleri. |
| **Digest durumu** | `panel_push_digest_state` ile aynı olay için tekrar bildirim gönderilmesi önlenir. |
| **Canlı takip** | Kurye konumu periyodik gönderilir; işletme ekranı konumu yoklayarak haritada gösterir. |

Bildirim gönderimi, teslimat işlemini **bloklamaz**: hata alsa bile sipariş işlemi tamamlanır (`try/catch` ile ayrıştırılmış).

---

## 10. Operasyon: dağıtım ve yedekleme

- **Canlı kurulum kontrol listesi:** Nginx `deny` include'u, TLS'in PHP tarafından algılanması (`X-Forwarded-Proto`), FCM servis hesabı dosyası (`chmod 600`), doğrulama için `curl` ile hassas yolların **403** döndüğünün test edilmesi.
- **Yedekleme:** CLI betiği SQL dökümü + muhasebe CSV paketi üretir; cron ile aylık çalıştırılabilir; yönetim panelinden de elle tetiklenir. Yedek klasörü web'den erişime kapalıdır.
- **Veri güncelleme:** Şema değişiklikleri sıralı migration dosyalarıyla; canlıya geçişte "yedek al → migration → doğrulama" sırası izlenir.
- **Test/demo hesapları** yalnızca yerel ortam içindir; canlıda çalıştırılmaz.

---

## 11. Pazarlama analizi

### 11.1 Konumlandırma

> **"Restoranların kurye ihtiyacını tek yerden karşılayın; kuryeler için şeffaf ve düzenli iş akışı."**

KuryeGO bir **iki taraflı pazar yeri (marketplace)**'dir: bir yanda kurye arayan işletmeler, diğer yanda iş arayan kuryeler. Vitrinde ana slogan *"Şehrin Hızına KuryeGO Yetişir"* ile **hız + güven + profesyonellik** vaadi öne çıkar.

### 11.2 Hedef kitle

| Segment | İhtiyaç | KuryeGO'nun cevabı |
|---|---|---|
| **Restoran, kafe, waffle/pastane** | Pik saatlerde kurye | Dakikalar içinde havuza düşen talep, canlı takip |
| **Çiçekçi, market, butik** | Düzensiz ama acil teslimat | Sabit kadro gerektirmeden talep başı ödeme |
| **Küçük zincirler** | Çok şube, tek muhasebe | Tek panelde tahakkuk ve PDF raporlar |
| **Bağımsız kuryeler** | Düzenli iş, şeffaf kazanç | Havuzdan seçme, kazanç ekranı, net ödeme takibi |

Vitrinde **yerel referans işletmeler** (onaylı işletmelerin logo şeridi) otomatik gösterilir; bu, küçük bir şehirde **sosyal kanıt** ve "komşum da kullanıyor" etkisi yaratır.

### 11.3 Değer önerileri

**İşletme için**
1. Kurye kadrosu kurmadan esnek teslimat kapasitesi
2. Yakındaki kuryeleri haritada görme, **tercih edilen kuryeyi** seçebilme
3. Canlı takip + sipariş geçmişi + şeffaf, kayıtlı ücretlendirme
4. İlk 3 dakikada **ücretsiz iptal**

**Kurye için**
1. Havuzdan, uygun olduğunda iş seçme
2. Her teslimde **önceden bilinen** kazanç (tarife × paket adedi)
3. "Paranız nerede?" ekranı: ödenecek / ödenen ayrımı
4. Telefon bildirimleri ve işletmeyle sipariş içi sohbet

**Yönetici/platform için**
1. Tek ekranda onay, operasyon, tahsilat, ödeme
2. Tarife geçmişi ile ileriye dönük fiyat değişikliklerinde risk yok
3. Denetim izi (olay kaydı) ve düzenli yedekleme

### 11.4 Müşteri yolculuğu ve huni

```mermaid
flowchart LR
  A[Farkındalık<br/>vitrin · sosyal medya · mağaza uygulaması] --> B[İlgi<br/>nasıl çalışır · referanslar]
  B --> C[Kayıt<br/>İşyeri Oluşturun / Kurye Olun]
  C --> D[Onay<br/>yönetici doğrular]
  D --> E[İlk sipariş<br/>kurye çağır]
  E --> F[Alışkanlık<br/>tekrar sipariş · bildirim]
  F --> G[Tavsiye<br/>referans listesi · ağızdan ağıza]
```

**Vitrin sitesi mesaj akışı:** Hero (vaat + mağaza rozetleri) → referans işletme şeridi → *"Nasıl çalışır?"* 3 adım (kayıt · kurye havuzu · çalışma düzeni) → telefon mockup'ı ile ürün gösterimi (5–6 adımlı akış) → indirme çağrısı → kampanya bannerı → yasal belgeler.

İki net **CTA** vardır: **"İşyeri Oluşturun"** ve **"KuryeGO kuryesi olun"**; ikisi de üst menüde sabittir ve kayıt formuna götürür. Mobil indirme için App Store / Google Play rozetleri iki yerde tekrarlanır.

### 11.5 Pazarlama kanalları (mevcut + öneri)

| Kanal | Durum | Öneri |
|---|---|---|
| Vitrin sitesi (SEO) | Var | Şehir/ilçe odaklı sayfalar ("Kahta kurye" gibi yerel arama niyeti), şema işaretlemesi (LocalBusiness), blog |
| Mobil mağazalar | Var | ASO: anahtar kelimeler, ekran görüntüleri, yorum toplama akışı |
| Sosyal medya | LinkedIn, Instagram, YouTube bağlı | Kısa videolar: "30 saniyede kurye çağır", işletme hikâyeleri |
| Saha satışı | — | Pik saat öncesi yerel esnaf ziyareti, işletme başına ilk hafta ücretsiz deneme |
| Kurye kazanımı | "Kurye olun" formu | Mahalle/üniversite/motor kulüpleri, yönlendirme bonusu |
| İş ortaklığı | **Partner API** hazır | Yazılım/POS firmaları ve ajanslarla toplu işletme açılışı (hesap sistem dışından açılabiliyor) |
| Kampanya | Vitrinde banner (yazılım + sosyal medya paketi, %30) | Çapraz satış paketi: kurye + dijital pazarlama |

### 11.6 Fiyatlandırma stratejisi

- **Talep başı × paket adedi (1–3)** basit ve anlaşılırdır.
- **İşletme bazlı özel tarife** tanımlanabilir (hacim indirimi, anlaşmalı işletme).
- Kurye tarifesi **işletme tarifesinden bağımsız** olduğu için marj, bölge/dönem bazında ayarlanabilir.
- Ücretsiz iptal penceresi (3 dk) güveni artırır; sonrasında ücret, kurye emeğini korur.

### 11.7 Rekabet avantajı ve risk

| Güçlü yönler | Riskler |
|---|---|
| Yerel odak, hafif ve hızlı sistem | İki taraflı pazarda "tavuk-yumurta": yeterli kurye olmadan işletme, işletme olmadan kurye gelmez |
| Şeffaf, kayıtlı muhasebe (kısmi tahsil dahil) | Büyük oyuncuların (kurye platformları) fiyat/kapsama baskısı |
| Web + mobil + panel bütünlüğü | Kurye hukuki statüsü ve sorumluluk (kurye "bağımsız") |
| Partner API ile kolay işletme açılışı | Nakit/IBAN akışında tahsilat disiplini |

### 11.8 İzlenmesi önerilen metrikler (KPI)

| Alan | Metrik |
|---|---|
| Edinim | Kayıt sayısı, onay oranı, kayıttan **ilk siparişe** geçen süre |
| Aktivasyon | İlk 7 günde sipariş veren işletme oranı |
| Operasyon | Talep → üstlenme süresi (**havuz bekleme**), teslim süresi, iptal oranı, ücretsiz/ücretli iptal oranı |
| Arz | Aktif kurye sayısı, saat başına müsait kurye, kurye başına teslim |
| Gelir | Sipariş başı marj, aylık tahakkuk, **tahsilat gecikmesi** (bekleyen bakiye) |
| Elde tutma | Aylık aktif işletme, 30/60/90 gün elde tutma, kurye terk oranı |

> Not: Bu metriklerin çoğu, mevcut `delivery_requests` ve `delivery_request_events` tablolarındaki zaman damgalarından **ek altyapı olmadan** hesaplanabilir.

### 11.9 SWOT

| | |
|---|---|
| **S** — Güçlü | Uçtan uca çalışan ürün (3 panel + mobil + API), şeffaf muhasebe, düşük işletme maliyeti (tek bağımlılık), yerel referanslar |
| **W** — Zayıf | Yoklama (polling) tabanlı anlık güncelleme, otomatik test yok, tek sunucu mimarisi, ödeme geçidi yok (tahsilat manuel) |
| **O** — Fırsat | Yakın ilçe/şehirlere kopyalama, POS entegrasyonları, kurumsal kurye paketleri, dijital pazarlama çapraz satışı |
| **T** — Tehdit | Büyük platformlar, kurye arzındaki dalgalanma, mevzuat (kurye çalışma biçimi, KVKK) |

---

## 12. Teknik gözlemler ve geliştirme önerileri

Kod incelemesinden çıkan, **öncelik sırasına göre** gözlemler (hiçbiri bir güvenlik açığı iddiası değildir; olgun bir sistemi bir sonraki seviyeye taşıma listesi):

| # | Gözlem | Öneri |
|---|---|---|
| 1 | **Hız sınırlama IP'si** `REMOTE_ADDR`'dan okunur. Uygulama bir ters vekil (Nginx/CDN) arkasındaysa tüm istekler aynı IP görünebilir. | Güvenilir vekil listesi tanımlayıp `X-Forwarded-For`'u yalnızca o durumda kullanın. |
| 2 | Hız sınırlayıcı **dosya tabanlı**; çok sunuculu ortamda paylaşılmaz. | Redis/DB tabanlı kovaya geçiş (ölçeklenince). |
| 3 | **T.C. kimlik numarası** ve VKN veritabanında düz metin. | Alan düzeyinde şifreleme veya en azından erişim denetimi/log; saklama süresi politikası (KVKK veri minimizasyonu). |
| 4 | **Token süresi dokümanda ~90 gün**, kodda **30 gün**. | Belgeyi koda eşitleyin (ya da süreyi bilinçli seçip ikisini aynı yapın). |
| 5 | Mobil API belgesinde "CORS açık" yazıyor; kod ise yalnızca aynı host/localhost'a izin veriyor. | Mobil yerel uygulamalar `Origin` göndermediği için sorun yok; belgeyi netleştirin. |
| 6 | CSP'de `style-src 'unsafe-inline'`. | Satır içi stilleri azaltıp nonce/hash'e geçiş. |
| 7 | Gerçek zamanlılık **yoklama** ile; kullanıcı arttıkça gereksiz sorgu yükü. | Server-Sent Events / WebSocket veya yoklama aralığını uyarlanır yapma. |
| 8 | Otomatik **test** (birim/entegrasyon) yok. | Özellikle muhasebe (FIFO, kısmi tahsil, iptal penceresi) için test paketi — para işleyen kod en çok burada riske girer. |
| 9 | Claim akışında "meşgul mü?" kontrolü ile atama **aynı transaction'da** değil. | Kurye satırı kilidi (`SELECT ... FOR UPDATE`) ile atomik hâle getirme; aynı anda iki talep üstlenme ihtimalini sıfırlar. |
| 10 | İşletme tahsilatı ve kurye ödemeleri yönetici tarafından **manuel** işaretleniyor; sistemde ödeme geçidi yok. | Ödeme geçidi / sanal POS ve otomatik mutabakat. |
| 11 | Yedekler aynı sunucuda tutuluyor (varsayılan). | Dışarıya (nesne depolama) şifreli kopya. |

---

## 13. Yayın güvenliği kuralları

Canlı sistemi riske atmamak için:

- Bu depo **yalnızca** `README.md` ve `docs/images/` içerir. **Kaynak kodu bu depoya eklemeyin.**
- Ekran görüntülerini canlı panellerden değil, **demo veriyle** üretin (gerçek kişi, telefon, adres, tutar görünmesin).
- `config/*.php` (veritabanı, FCM, Web Push, partner, yedek), `uploads/`, `storage/`, `database/*.sql` dökümleri ve `*.json` servis hesabı dosyaları **hiçbir depoya** eklenmemelidir.
- Dokümantasyonda gerçek alan adı dışında sunucu IP'si, dosya yolu veya anahtar paylaşmayın.
- Demo ortamı canlı veritabanına **bağlanmamalıdır**.

---

<sub>KuryeGO · Powered by Meridya.net — Bu doküman sistemin teorik/kavramsal açıklamasıdır; kaynak kod içermez.</sub>
