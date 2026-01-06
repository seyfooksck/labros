# Prompt 9: Test/Analiz Yönetimi

## Amaç
Numunelere test tanımlama, sonuç girişi ve onay sistemi.

## Özellikler

### Test Tanımlama
- Numune için test ataması
- Çoklu test ekleme
- Test parametreleri tanımlama
- Referans değer tanımlama

### Sonuç Girişi
- Kullanıcıya göre kısıtlı test erişimi
- Parametre bazlı sonuç girişi
- Otomatik validasyon (referans aralık kontrolü)
- Normal/anormal sonuç işaretleme

### Onay Süreci
```
Sonuç Girişi → Kontrol → Onay → Raporlama
```

### Laboratuvar Kullanıcı Kısıtlamaları
- Her kullanıcı sadece yetkili olduğu testlere erişebilir
- Sonuç girişi yapan ve onaylayan farklı olmalı
- İki aşamalı onay sistemi (opsiyonel)

### Arayüz Bileşenleri
- Test atama formu
- Sonuç giriş ekranı (kullanıcıya özel)
- Test durumu dashboard
- Onay bekleyen testler listesi

## Prompt
"Test/Analiz yönetimi modülünü oluştur:
1. Test CRUD servisleri
2. Numune-Test ilişkisi yönetimi
3. Kullanıcı bazlı test erişim kontrolü
4. Sonuç giriş servisi (validasyonlu)
5. Onay workflow servisi
6. Bootstrap ile test atama formu
7. Sonuç giriş ekranı (sadece yetkili testler görünür)
8. Onay ekranı (yetkili kullanıcılar için)
9. Test durumu dashboard
10. Referans aralık dışı sonuçlar için uyarı sistemi
11. Test sonuçlarını Excel'e aktarma (exceljs ile - referans değerler, sonuçlar, durumlar)
12. Aktivite loglama"
