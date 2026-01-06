# Prompt 4: Firma Yönetimi

## Amaç
Teklif verilecek firmaların yönetimi için CRUD işlemleri ve arayüz.

## Özellikler

### Firma İşlemleri
- Firma ekleme
- Firma düzenleme
- Firma silme (soft delete)
- Firma listeleme
- Firma arama ve filtreleme
- Firma detay görüntüleme
- Firmaya ait teklif geçmişi

### Arayüz Bileşenleri
- Firma listesi tablosu (DataTable)
- Firma ekleme/düzenleme modal
- Firma detay sayfası
- Firma arama ve filtre paneli

### Validasyonlar
- Vergi numarası formatı kontrolü
- Email formatı kontrolü
- Telefon formatı kontrolü
- Zorunlu alan kontrolleri

## Prompt
"Firma yönetimi modülünü oluştur:
1. Mongoose Company modeli için CRUD servisleri
2. Firma listesi için paginated API
3. Firma arama ve filtreleme (isim, vergi no, durum)
4. Bootstrap ile firma listesi sayfası (DataTables kullanarak)
5. Firma ekleme/düzenleme için modal form
6. Firma detay sayfası (firma bilgileri + teklif geçmişi)
7. Form validasyonları (client ve server side)
8. Firma listesini Excel'e aktarma (exceljs ile formatlı tablo)
9. Tüm işlemler için aktivite loglama"
