# LABROS - Laboratuvar Bilgi Yönetim Sistemi Promptları

## Proje Özeti
Bu klasör, Electron + MongoDB (Mongoose) + Bootstrap tabanlı laboratuvar bilgi yönetim sistemi (LIMS) geliştirmek için kullanılacak AI promptlarını içerir.

## Teknoloji Stack
- **Frontend**: Electron (Chromium), HTML5, CSS3, JavaScript, Bootstrap 5
- **Backend**: Node.js (Electron main process)
- **Veritabanı**: MongoDB (Mongoose ODM)
- **PDF**: PDFKit
- **Zamanlama**: node-cron
- **Excel**: exceljs
- **Mail**: Nodemailer
- **Barkod**: JsBarcode / bwip-js
- **Grafikler**: Chart.js

## Prompt Sıralaması (Önerilen Geliştirme Akışı)

### Faz 1: Temel Altyapı
1. [01-proje-kurulumu.md](prompts/01-proje-kurulumu.md) - Proje yapısı ve bağımlılıklar
2. [02-veritabani-modelleri.md](prompts/02-veritabani-modelleri.md) - Tüm Mongoose şemaları
3. [15-electron-entegrasyonu.md](prompts/15-electron-entegrasyonu.md) - Electron yapılandırması

### Faz 2: Kullanıcı ve Yetkilendirme
4. [03-kullanici-yonetimi.md](prompts/03-kullanici-yonetimi.md) - Auth ve kullanıcı yönetimi

### Faz 3: Temel İş Modülleri
5. [04-firma-yonetimi.md](prompts/04-firma-yonetimi.md) - Firma CRUD
6. [05-teklif-yonetimi.md](prompts/05-teklif-yonetimi.md) - Teklif sistemi
7. [08-numune-yonetimi.md](prompts/08-numune-yonetimi.md) - Numune ve barkod
8. [09-test-analiz-yonetimi.md](prompts/09-test-analiz-yonetimi.md) - Test/analiz yönetimi
### Faz 4: Çıktı ve İletişim
9. [06-pdf-olusturma.md](prompts/06-pdf-olusturma.md) - PDF oluşturma
10. [07-mail-gonderimi.md](prompts/07-mail-gonderimi.md) - Mail sistemi

### Faz 5: Raporlama ve İzleme
11. [10-raporlama.md](prompts/10-raporlama.md) - Raporlama sistemi
12. [11-log-yonetimi.md](prompts/11-log-yonetimi.md) - Log ve aktivite

### Faz 6: Sistem Yönetimi
13. [12-yedekleme.md](prompts/12-yedekleme.md) - Yedekleme sistemi
14. [14-ayarlar.md](prompts/14-ayarlar.md) - Sistem ayarları

### Faz 7: Arayüz Tamamlama
15. [13-dashboard-arayuz.md](prompts/13-dashboard-arayuz.md) - Dashboard ve navigasyon

## Kullanım

Her prompt dosyasını sırayla AI asistanına vererek ilgili modülü geliştirin. Her prompt:
- **Amaç**: Modülün ne yapacağını açıklar
- **Özellikler**: Detaylı fonksiyon listesi
- **Prompt**: AI'a verilecek komut metni

## Modül Bağımlılıkları

```
Proje Kurulumu
      ↓
Veritabanı Modelleri
      ↓
Kullanıcı Yönetimi ←──────────────┐
      ↓                           │
Firma Yönetimi                    │
      ↓                           │
Teklif Yönetimi ──→ PDF ──→ Mail  │
      ↓                           │
Numune Yönetimi                   │
      ↓                           │
Test Yönetimi ────→ PDF ──→ Mail  │
      ↓                           │
Raporlama                         │
      ↓                           │
Log Yönetimi ─────────────────────┘
      ↓
Yedekleme
      ↓
Dashboard & Ayarlar
```

## Notlar

- Her modül geliştirildikten sonra test edilmeli
- Aktivite loglama her modüle entegre edilmeli
- Rol bazlı yetkilendirme kontrolleri her endpoint'te olmalı
- Türkçe karakter desteği tüm modüllerde sağlanmalı
