# Prompt 10: Raporlama Sistemi

## Amaç
Test sonuçları, istatistikler ve bakanlık formatında raporlama.

## Kullanılacak Kütüphaneler
- **exceljs**: Excel dosyası oluşturma ve dışa aktarma
- **node-cron**: Otomatik rapor zamanlama
- **Chart.js**: Grafik ve görselleştirme

## Rapor Türleri

### 1. Test Sonuç Raporu
- Numune bilgileri
- Tüm test sonuçları
- Referans değerler
- Onay bilgileri

### 2. Bakanlık Formatı Raporu
- Resmi format gereksinimleri
- Zorunlu alanlar
- Standart başlık/footer

### 3. İstatistik Raporları
- Günlük/haftalık/aylık test sayıları
- Firma bazlı analiz
- Kullanıcı performansı
- Anormal sonuç oranları

### 4. Performans Raporları
- Ortalama sonuç süresi
- Bekleyen test sayıları
- Kullanıcı iş yükü dağılımı

### 5. Aktivite Raporları
- Kullanıcı bazlı aktivite özeti
- İşlem türü dağılımı
- Zaman bazlı analiz

## Prompt
"Raporlama modülünü oluştur:
1. Test sonuç raporu oluşturma servisi
2. Bakanlık formatı rapor şablonu ve servisi
3. İstatistik rapor servisi (aggregation queries)
4. Performans rapor servisi
5. Aktivite rapor servisi
6. Bootstrap ile rapor dashboard sayfası
7. Rapor filtreleme (tarih, firma, kullanıcı)
8. Grafik/chart bileşenleri (Chart.js kullanarak)
9. PDF dışa aktarma (PDFKit kullanarak)
10. Excel dışa aktarma servisi (exceljs kullanarak - formatlı tablolar, çoklu sheet, stil desteği)
11. node-cron ile otomatik günlük/haftalık/aylık rapor oluşturma
12. Zamanlanmış rapor mail gönderimi
13. Rapor şablonları yönetimi"
