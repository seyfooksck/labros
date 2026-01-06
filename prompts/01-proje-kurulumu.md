# Prompt 1: Proje Kurulumu ve Temel Yapı

## Amaç
Electron + MongoDB (Mongoose) + Bootstrap tabanlı laboratuvar bilgi yönetim sistemi için temel proje yapısını oluştur.

## Gereksinimler
- Node.js ve npm kullanılacak
- Electron framework
- MongoDB veritabanı (Mongoose ODM)
- Bootstrap 5 UI framework
- node-cron (zamanlanmış görevler)
- exceljs (Excel dışa aktarma)
- Modüler klasör yapısı

## İstenen Çıktı
```
labros/
├── src/
│   ├── main/           # Electron main process
│   ├── renderer/       # Frontend (HTML, CSS, JS)
│   │   ├── pages/
│   │   ├── components/
│   │   ├── styles/
│   │   └── scripts/
│   ├── database/       # Mongoose modelleri ve bağlantı
│   ├── services/       # İş mantığı servisleri
│   ├── utils/          # Yardımcı fonksiyonlar
│   └── config/         # Konfigürasyon dosyaları
├── assets/             # Statik dosyalar (resimler, fontlar)
├── logs/               # Log dosyaları
├── backups/            # Yedekleme dosyaları
├── package.json
└── README.md
```

## Prompt
"Electron, Mongoose (MongoDB), Bootstrap 5 kullanan bir laboratuvar bilgi yönetim sistemi (LIMS) için temel proje yapısını oluştur. Package.json dosyasında gerekli tüm bağımlılıkları tanımla (node-cron, exceljs, pdfkit, nodemailer, bcrypt, jsbarcode, chart.js dahil). Electron main ve renderer process dosyalarını oluştur. MongoDB bağlantı konfigürasyonunu ayarla. Bootstrap 5 ile temel bir layout şablonu hazırla."
