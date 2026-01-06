# Prompt 11: Log ve Aktivite Yönetimi

## Amaç
Tüm sistem aktivitelerinin loglanması ve yöneticiler için log görüntüleme.

## Log Türleri

### 1. Kullanıcı Aktivite Logları
- Login/Logout
- CRUD işlemleri
- Rapor oluşturma
- PDF/Mail gönderimi

### 2. Sistem Logları
- Hata logları
- Performans logları
- Veritabanı işlemleri

### 3. Güvenlik Logları
- Başarısız login denemeleri
- Yetki ihlalleri
- Kritik işlemler

## Log Formatı
```javascript
{
  timestamp: Date,
  user: ObjectId,
  action: String,
  module: String,
  description: String,
  ipAddress: String,
  details: Object,
  severity: Enum ['info', 'warning', 'error', 'critical']
}
```

## Kullanılacak Kütüphaneler
- **exceljs**: Log verilerini Excel'e aktarma
- **node-cron**: Otomatik log arşivleme zamanlaması

## Arayüz Özellikleri
- Canlı log görüntüleme
- Filtreleme (tarih, kullanıcı, modül, severity)
- Arama
- Log dışa aktarma (CSV, JSON, Excel)
- Log arşivleme

## Prompt
"Log yönetimi modülünü oluştur:
1. Merkezi logging servisi
2. Aktivite log middleware (tüm route'lar için)
3. Hata log yakalama (global error handler)
4. Log veritabanı modeli (ayrı collection)
5. Bootstrap ile log görüntüleme sayfası
6. Gerçek zamanlı log streaming (WebSocket ile)
7. Gelişmiş filtreleme ve arama
8. Log dışa aktarma servisi:
   - CSV formatında export
   - JSON formatında export
   - Excel formatında export (exceljs ile formatlı, filtreli, renkli)
9. node-cron ile otomatik log arşivleme (30 gün sonra)
10. Log özet dashboard (yöneticiler için)
11. Zamanlanmış log temizleme görevi"
