# Prompt 8: Numune Yönetimi ve Barkod Sistemi

## Amaç
Teklif sonrası alınan numunelerin kaydı, barkod oluşturma ve takip sistemi.

## Özellikler

### Numune İşlemleri
- Numune kayıt (teklif ile ilişkili)
- Numune düzenleme
- Numune listeleme ve arama
- Numune durumu takibi
- Numune geçmişi görüntüleme

### Barkod Sistemi
- Her numune için benzersiz barkod oluşturma
- Barkod formatı: LAB-YYYYMMDD-XXXX
- Barkod yazdırma (etiket yazıcı)
- Barkod okuma/tarama desteği

### Numune Durumları
```
Kabul Edildi → İşlemde → Tamamlandı → Raporlandı
```

### Arayüz Bileşenleri
- Numune kayıt formu
- Numune listesi (filtrelenebilir)
- Barkod görüntüleme ve yazdırma
- Numune detay sayfası (testler dahil)
- Hızlı barkod arama

## Prompt
"Numune yönetimi modülünü oluştur:
1. Numune CRUD servisleri
2. Otomatik barkod oluşturma (JsBarcode veya bwip-js kullanarak)
3. Numune-Teklif ilişkisi
4. Numune durumu yönetimi
5. Bootstrap ile numune kayıt formu (teklif seçimi ile)
6. Numune listesi sayfası (DataTables)
7. Barkod görüntüleme ve yazdırma fonksiyonu
8. Barkod ile hızlı numune arama
9. Numune detay sayfası
10. Numune listesini Excel'e aktarma (exceljs ile - durum, tarih filtreli)
11. Aktivite loglama"
