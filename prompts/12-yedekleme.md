# Prompt 12: Yedekleme Sistemi

## Amaç
Günlük otomatik yedekleme ve yedek yönetimi sistemi.

## Kullanılacak Kütüphaneler
- **node-cron**: Zamanlanmış yedekleme görevleri
- **exceljs**: Yedekleme raporlarını Excel'e aktarma

## Özellikler

### Yedekleme Türleri
- Tam veritabanı yedeği
- Artımlı yedekleme
- PDF/dosya yedeği

### Otomatik Yedekleme
- Günlük otomatik yedekleme (gece saatlerinde)
- Zamanlama ayarları
- Yedekleme bildirimleri

### Yedek Yönetimi
- Yedek listesi görüntüleme
- Yedek geri yükleme
- Eski yedekleri silme (retention policy)
- Yedek boyutu kontrolü

### Yedek Depolama
- Yerel depolama
- Harici disk desteği
- Opsiyonel: Bulut depolama

## Prompt
"Yedekleme modülünü oluştur:
1. MongoDB yedekleme servisi (mongodump kullanarak)
2. Dosya yedekleme servisi (PDF'ler, loglar)
3. node-cron ile zamanlayıcı servisi:
   - Günlük yedekleme (her gece 02:00)
   - Haftalık tam yedekleme (Pazar 03:00)
   - Özelleştirilebilir cron ifadeleri
4. Günlük otomatik yedekleme görevi
5. Yedek geri yükleme servisi
6. Yedek saklama politikası (retention - otomatik eski yedek silme)
7. Bootstrap ile yedekleme yönetim sayfası
8. Yedekleme geçmişi ve durumu
9. Manuel yedekleme tetikleme
10. Yedekleme bildirimleri (başarılı/başarısız - mail ile)
11. Yedekleme raporu oluşturma (exceljs ile)
12. Zamanlanmış görev yönetim arayüzü"
