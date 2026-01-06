# Prompt 7: Mail Gönderimi

## Amaç
Nodemailer ile teklif ve rapor mail gönderim sistemi.

## Kullanılacak Kütüphane
- Nodemailer

## Mail Türleri

### 1. Teklif Maili
- Konu: "Teklif - [Teklif No] - [Firma Adı]"
- Gövde: Profesyonel teklif açıklama metni
- Ek: Teklif PDF'i

### 2. Test Sonuç Maili
- Konu: "Test Sonuçları - [Numune Kodu] - [Firma Adı]"
- Gövde: Sonuç bildirimi metni
- Ek: Sonuç raporu PDF'i

### 3. Bildirim Mailleri
- Yeni kullanıcı hoşgeldin maili
- Şifre sıfırlama maili
- Sistem bildirimleri

## Özellikler
- SMTP konfigürasyonu (ayarlardan)
- HTML mail şablonları
- Çoklu alıcı desteği
- CC/BCC desteği
- Dosya eki gönderme
- Mail gönderim logu
- Gönderim durumu takibi

## Prompt
"Nodemailer kullanarak mail gönderim servisi oluştur:
1. SMTP konfigürasyon yönetimi (settings'den)
2. HTML mail şablon sistemi (handlebars veya ejs)
3. Teklif mail gönderme fonksiyonu (PDF ekli)
4. Test sonuç maili gönderme fonksiyonu (PDF ekli)
5. Genel bildirim maili gönderme fonksiyonu
6. Mail gönderim kuyruğu (çoklu mail için)
7. Gönderim durumu loglama
8. Mail ayarları için Bootstrap arayüz
9. Mail önizleme özelliği
10. Hata yönetimi ve yeniden deneme mekanizması"
