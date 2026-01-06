# Prompt 6: PDF Oluşturma

## Amaç
Teklifler ve test sonuç raporları için PDF çıktı sistemi.

## Kullanılacak Kütüphane
- PDFKit veya pdf-lib

## PDF Türleri

### 1. Teklif PDF'i
- Firma logosu
- Firma bilgileri
- Teklif numarası ve tarihi
- Analiz/parametre listesi ve fiyatları
- Toplam tutar (KDV dahil/hariç)
- Geçerlilik süresi
- Ödeme koşulları
- İmza alanı

### 2. Test Sonuç Raporu PDF'i
- Laboratuvar logosu ve bilgileri
- Numune bilgileri ve barkodu
- Firma bilgileri
- Test sonuçları tablosu
- Referans değerler
- Onay bilgileri (yapan, onaylayan)
- Tarih ve imza alanı

### 3. Bakanlık Formatı Raporu
- Bakanlığın belirlediği standart format
- Gerekli tüm zorunlu alanlar
- Resmi başlık ve footer

## Prompt
"PDFKit kullanarak PDF oluşturma servisi oluştur:
1. PDF şablon yönetimi (header, footer, logo)
2. Teklif PDF'i oluşturma fonksiyonu
3. Test sonuç raporu PDF'i oluşturma fonksiyonu
4. Bakanlık formatında rapor PDF'i oluşturma fonksiyonu
5. Türkçe karakter desteği (font ayarları)
6. Tablo oluşturma yardımcı fonksiyonu
7. PDF'i dosya sistemine kaydetme
8. PDF önizleme (Electron'da)
9. PDF'lerin veritabanında path olarak kaydedilmesi"
