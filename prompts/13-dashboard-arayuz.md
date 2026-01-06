# Prompt 13: Ana Dashboard ve Navigasyon

## Amaç
Kullanıcı rolüne göre özelleştirilmiş ana dashboard ve genel arayüz yapısı.

## Dashboard Bileşenleri

### Genel İstatistikler
- Bugünkü numune sayısı
- Bekleyen testler
- Bekleyen onaylar
- Günlük teklif sayısı

### Acil/Öncelikli İşler
- Acil numuneler listesi
- Yüksek öncelikli teklifler
- Geciken işler uyarısı

### Grafikler
- Haftalık test trendi
- Durum dağılımı (pie chart)
- Kullanıcı performansı

### Hızlı Erişim
- Son işlemler
- Sık kullanılan fonksiyonlar
- Bildirimler

## Rol Bazlı Dashboard
- **Admin**: Tüm istatistikler + sistem durumu
- **Laboratuvar**: Atanan testler + bekleyen işler
- **Teklif**: Teklifler + firma özeti
- **Raporlama**: Rapor istatistikleri

## Navigasyon
- Sol menü (collapsible)
- Üst bar (kullanıcı info, bildirimler)
- Breadcrumb

## Prompt
"Ana dashboard ve navigasyon sistemini oluştur:
1. Rol bazlı dashboard view servisi
2. İstatistik aggregation servisleri
3. Bootstrap ile responsive layout şablonu
4. Sol navigasyon menüsü (rol bazlı görünürlük)
5. Üst bar (kullanıcı dropdown, bildirimler)
6. Dashboard kartları (istatistikler)
7. Chart.js ile grafikler
8. Acil/öncelikli işler widget'ı
9. Son işlemler listesi
10. Bildirim sistemi (toast/alert)"
