# Prompt 15: Electron Entegrasyonu ve Modüler Alt Uygulama Yapısı

## Amaç
Tek bir ana Electron uygulaması içinde 4 farklı alt uygulama modülü ile kullanıcı yetkisine göre erişim sağlayan masaüstü uygulama sistemi.

## Uygulama Mimarisi

### Ana Uygulama (LABROS Launcher)
- Tek bir kurulum dosyası
- Kullanıcı girişi sonrası yetki kontrolü
- Yetkiye göre alt uygulama modüllerinin yüklenmesi/aktifleştirilmesi
- Ortak ayarlar ve veritabanı bağlantısı

### Alt Uygulama Modülleri

#### 1. Teklif Modülü (LABROS Teklif)
**Hedef Kullanıcılar**: Teklif Uzmanı, Yönetici, Süper Admin
**Özellikler**:
- Firma yönetimi (ekleme, düzenleme, listeleme)
- Teklif oluşturma ve yönetimi
- Teklif PDF oluşturma ve gönderme
- Fiyatlandırma ve indirim yönetimi
- Teklif takip ve durum güncelleme
- Mail gönderimi (teklif onay/red bildirimleri)

#### 2. Numune Alım Modülü (LABROS Numune)
**Hedef Kullanıcılar**: Numune Kabul Personeli, Laboratuvar Sorumlusu, Süper Admin
**Özellikler**:
- Numune kabul ve kayıt
- Numune etiket/barkod yazdırma
- Numune durum takibi
- Numune reddi ve iade işlemleri
- Firma/müşteri bilgisi görüntüleme (salt okunur)
- Numune fotoğraf ekleme

#### 3. Laboratuvar Modülü (LABROS Lab)
**Hedef Kullanıcılar**: Laboratuvar Teknisyeni, Laboratuvar Sorumlusu, Süper Admin
**Özellikler**:
- Test atama ve yönetimi
- Analiz sonucu girişi
- Kalibrasyon ve cihaz yönetimi
- Metot yönetimi
- Referans değer kontrolü
- Test onay/red işlemleri
- Çalışma listesi görüntüleme

#### 4. Rapor Modülü (LABROS Rapor)
**Hedef Kullanıcılar**: Raporlama Uzmanı, Laboratuvar Sorumlusu, Yönetici, Süper Admin
**Özellikler**:
- Test raporu oluşturma ve PDF üretimi
- Rapor onay süreçleri
- Rapor düzeltme ve revizyon
- Rapor arşivi ve arama
- Rapor mail gönderimi
- İstatistik ve dashboard görüntüleme
- Denetim raporları

## Yetki-Modül Erişim Matrisi

| Rol | Teklif | Numune | Lab | Rapor |
|-----|--------|--------|-----|-------|
| Süper Admin | ✓ | ✓ | ✓ | ✓ |
| Yönetici | ✓ | ✓ | ✓ | ✓ |
| Laboratuvar Sorumlusu | - | ✓ | ✓ | ✓ |
| Laboratuvar Teknisyeni | - | - | ✓ | - |
| Teklif Uzmanı | ✓ | - | - | - |
| Numune Kabul Personeli | - | ✓ | - | - |
| Raporlama Uzmanı | - | - | - | ✓ |

## Electron Özellikleri

### Main Process
- Pencere yönetimi (her modül için ayrı BrowserWindow opsiyonu)
- Dinamik menü sistemi (aktif modüle göre)
- Tray icon (aktif modüller gösterimi)
- Auto-updater (modül bazlı güncelleme)
- Crash reporting

### Modül Yönetimi
- Lazy loading (sadece yetkili modüller yüklenir)
- Modül aktivasyon/deaktivasyon
- Modüller arası veri paylaşımı
- Ortak servis katmanı

### IPC İletişimi
- Main-Renderer arası güvenli iletişim
- Context isolation
- Preload scripts (modül bazlı)
- Modüller arası event sistemi

### Dosya Sistemi
- PDF kaydetme dialog
- Dosya seçme
- Yedekleme konumu seçme
- Modül bazlı dosya yolları

### Yazdırma
- PDF yazdırma
- Barkod etiketi yazdırma
- Sessiz yazdırma desteği
- Yazıcı profilleri (modül bazlı)

### Sistem Entegrasyonu
- Başlangıçta otomatik açılma
- Sistem tray'de çalışma
- Masaüstü bildirimleri (modül bazlı)

## Veritabanı Yapısı Eklentisi

### Tablo: user_module_access
```sql
CREATE TABLE user_module_access (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    module_code TEXT NOT NULL, -- 'teklif', 'numune', 'lab', 'rapor'
    is_active INTEGER DEFAULT 1,
    granted_at TEXT DEFAULT CURRENT_TIMESTAMP,
    granted_by INTEGER,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (granted_by) REFERENCES users(id),
    UNIQUE(user_id, module_code)
);
```

### Tablo: modules
```sql
CREATE TABLE modules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    code TEXT UNIQUE NOT NULL, -- 'teklif', 'numune', 'lab', 'rapor'
    name TEXT NOT NULL,
    description TEXT,
    icon TEXT,
    version TEXT,
    is_active INTEGER DEFAULT 1,
    display_order INTEGER DEFAULT 0
);

-- Varsayılan modüller
INSERT INTO modules (code, name, description, icon, display_order) VALUES
('teklif', 'LABROS Teklif', 'Firma ve teklif yönetimi modülü', 'file-invoice', 1),
('numune', 'LABROS Numune', 'Numune kabul ve takip modülü', 'vial', 2),
('lab', 'LABROS Lab', 'Laboratuvar test ve analiz modülü', 'flask', 3),
('rapor', 'LABROS Rapor', 'Raporlama ve arşiv modülü', 'file-alt', 4);
```

## Prompt
"Modüler Electron uygulaması oluştur:

### Adım 1: Ana Uygulama Yapısı
1. Main process yapılandırması (BrowserWindow, dinamik Menu)
2. Kullanıcı login sonrası modül erişim kontrolü
3. Yetkili modüllerin listesini getiren servis
4. Modül launcher/selector arayüzü (Bootstrap kartlar)

### Adım 2: Modül Yönetim Sistemi
5. ModuleManager sınıfı (modül yükleme, aktivasyon, deaktivasyon)
6. Her modül için ayrı renderer klasör yapısı:
   - /src/modules/teklif/
   - /src/modules/numune/
   - /src/modules/lab/
   - /src/modules/rapor/
7. Ortak bileşenler klasörü: /src/shared/
8. Modül bazlı preload scripts

### Adım 3: Modül İçerikleri
9. Teklif Modülü: Firma listesi, teklif oluşturma, teklif listesi, PDF önizleme
10. Numune Modülü: Numune kabul formu, numune listesi, barkod yazdırma, durum güncelleme
11. Lab Modülü: Test listesi, sonuç giriş formu, onay ekranı, çalışma listesi
12. Rapor Modülü: Rapor listesi, rapor oluşturma, PDF önizleme, arşiv arama

### Adım 4: Navigasyon ve Geçiş
13. Modüller arası geçiş (sidebar veya tab yapısı)
14. Breadcrumb navigasyon
15. Son kullanılan modül hafızası
16. Hızlı modül değiştirme kısayolları (Ctrl+1, Ctrl+2, vb.)

### Adım 5: Ortak Özellikler
17. Ortak header (kullanıcı bilgisi, bildirimler, ayarlar)
18. Ortak footer (bağlantı durumu, versiyon bilgisi)
19. Tema desteği (açık/koyu mod)
20. Modül bazlı ayarlar

### Adım 6: Paketleme ve Dağıtım
21. electron-builder ile tek installer oluşturma
22. Auto-updater konfigürasyonu
23. Development/Production mode ayrımı
24. Modül versiyon yönetimi"
