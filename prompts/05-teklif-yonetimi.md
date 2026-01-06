# Prompt 5: Teklif Yönetimi

## Amaç
Parametrelere göre teklif oluşturma, düzenleme, listeleme ve yönetim sistemi.

## Özellikler

### Teklif İşlemleri
- Teklif oluşturma (parametrelere göre)
- Teklif düzenleme
- Teklif silme (soft delete)
- Teklif listeleme ve arama
- Teklif durumu değiştirme
- Teklif önceliklendirme
- Acil teklif işaretleme
- Teklif arşivleme

### Teklif Parametreleri
- Analiz türleri ve fiyatları
- İndirim oranları
- KDV hesaplama
- Geçerlilik süresi

### Öncelik Sistemi
- Normal (varsayılan)
- Yüksek öncelik
- Acil (özel işaretleme ile)

### Durum Akışı
```
Taslak → Gönderildi → Onaylandı/Reddedildi → Arşivlendi
```

### Arayüz Bileşenleri
- Teklif listesi (filtrelenebilir, sıralanabilir)
- Teklif oluşturma wizard/form
- Teklif detay ve önizleme
- Öncelik ve acil durumu gösteren renkli etiketler

## Prompt
"Teklif yönetimi modülünü oluştur:
1. Teklif CRUD servisleri
2. Dinamik parametre/analiz seçimi ve fiyat hesaplama
3. Otomatik teklif numarası oluşturma (YYYY-MM-XXXX formatı)
4. Önceliklendirme ve acil işaretleme sistemi
5. Durum yönetimi ve geçiş kuralları
6. Bootstrap ile teklif listesi sayfası
7. Teklif oluşturma formu (firma seçimi, parametre ekleme, fiyat hesaplama)
8. Teklif önizleme modal
9. Filtre ve arama özellikleri (tarih, durum, öncelik, firma)
10. Teklif listesini Excel'e aktarma (exceljs ile - filtreli, özetli)
11. Tüm işlemler için aktivite loglama"
