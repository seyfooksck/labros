# Prompt 2: Veritabanı Modelleri (Mongoose Schemas)

## Amaç
Tüm sistem için gerekli Mongoose şemalarını ve modellerini oluştur.

## Gerekli Modeller

### 1. Firma (Company)
```javascript
- companyName: String (zorunlu)
- companyCode: String (benzersiz)
- taxNumber: String
- address: String
- phone: String
- email: String
- contactPerson: String
- createdAt: Date
- updatedAt: Date
- isActive: Boolean
```

### 2. Teklif (Quotation)
```javascript
- quotationNumber: String (benzersiz, otomatik)
- company: ObjectId (ref: Company)
- parameters: [{ name, price, unit }]
- totalPrice: Number
- priority: Enum ['normal', 'high', 'urgent']
- isUrgent: Boolean
- status: Enum ['draft', 'sent', 'approved', 'rejected', 'archived']
- validUntil: Date
- notes: String
- createdBy: ObjectId (ref: User)
- createdAt: Date
- updatedAt: Date
```

### 3. Numune (Sample)
```javascript
- sampleCode: String (benzersiz)
- barcode: String (benzersiz)
- quotation: ObjectId (ref: Quotation)
- company: ObjectId (ref: Company)
- sampleType: String
- receivedDate: Date
- status: Enum ['received', 'in-progress', 'completed', 'reported']
- assignedTests: [ObjectId] (ref: Test)
- createdBy: ObjectId (ref: User)
- createdAt: Date
```

### 4. Test/Analiz (Test)
```javascript
- testCode: String
- testName: String
- sample: ObjectId (ref: Sample)
- parameters: [{
    name: String,
    result: String,
    unit: String,
    referenceRange: String,
    status: Enum ['pending', 'completed']
  }]
- performedBy: ObjectId (ref: User)
- approvedBy: ObjectId (ref: User)
- performedAt: Date
- approvedAt: Date
- status: Enum ['pending', 'in-progress', 'completed', 'approved']
```

### 5. Kullanıcı (User)
```javascript
- username: String (benzersiz)
- email: String (benzersiz)
- password: String (hashed)
- firstName: String
- lastName: String
- role: ObjectId (ref: Role)
- department: Enum ['admin', 'laboratory', 'quotation', 'reporting']
- allowedTests: [String] (laboratuvar kullanıcıları için)
- isActive: Boolean
- lastLogin: Date
- createdAt: Date
```

### 6. Rol (Role)
```javascript
- roleName: String
- permissions: [{
    module: String,
    actions: [String] // create, read, update, delete
  }]
- defaultModuleAccess: [String] // ['teklif', 'numune', 'lab', 'rapor']
- description: String
```

### 7. Modül (Module)
```javascript
- code: String (benzersiz) // 'teklif', 'numune', 'lab', 'rapor'
- name: String // 'LABROS Teklif', 'LABROS Numune', etc.
- description: String
- icon: String // FontAwesome icon adı
- version: String
- isActive: Boolean
- displayOrder: Number
- createdAt: Date
- updatedAt: Date
```

### 8. Kullanıcı Modül Erişimi (UserModuleAccess)
```javascript
- user: ObjectId (ref: User)
- module: String // modül kodu: 'teklif', 'numune', 'lab', 'rapor'
- isActive: Boolean
- grantedAt: Date
- grantedBy: ObjectId (ref: User)
- revokedAt: Date
- revokedBy: ObjectId (ref: User)
```

### 9. Aktivite Log (ActivityLog)
```javascript
- user: ObjectId (ref: User)
- action: String
- module: String // hangi modülde işlem yapıldı
- description: String
- ipAddress: String
- timestamp: Date
- details: Object
```

### 10. Rapor (Report)
```javascript
- reportNumber: String
- sample: ObjectId (ref: Sample)
- tests: [ObjectId] (ref: Test)
- format: Enum ['standard', 'ministry'] // bakanlık formatı
- generatedBy: ObjectId (ref: User)
- generatedAt: Date
- pdfPath: String
- isSent: Boolean
- sentAt: Date
- sentTo: String
```

## Varsayılan Modül Verileri
```javascript
const defaultModules = [
  { code: 'teklif', name: 'LABROS Teklif', description: 'Firma ve teklif yönetimi', icon: 'file-invoice', displayOrder: 1 },
  { code: 'numune', name: 'LABROS Numune', description: 'Numune kabul ve takip', icon: 'vial', displayOrder: 2 },
  { code: 'lab', name: 'LABROS Lab', description: 'Laboratuvar test ve analiz', icon: 'flask', displayOrder: 3 },
  { code: 'rapor', name: 'LABROS Rapor', description: 'Raporlama ve arşiv', icon: 'file-alt', displayOrder: 4 }
];
```

## Varsayılan Rol-Modül Erişimleri
```javascript
const roleModuleDefaults = {
  'super_admin': ['teklif', 'numune', 'lab', 'rapor'],
  'yonetici': ['teklif', 'numune', 'lab', 'rapor'],
  'lab_sorumlusu': ['numune', 'lab', 'rapor'],
  'lab_teknisyeni': ['lab'],
  'teklif_uzmani': ['teklif'],
  'numune_kabul': ['numune'],
  'raporlama_uzmani': ['rapor']
};
```

## Prompt
"Mongoose kullanarak yukarıdaki şemalara göre tüm veritabanı modellerini oluştur. Her model için validasyon kuralları, indeksler ve gerekli middleware'leri (pre-save hooks vb.) ekle. Modeller arası ilişkileri (references) doğru şekilde tanımla. Timestamps özelliğini aktif et. 

**Modül sistemi için özel gereksinimler:**
1. Module şeması için varsayılan modül verilerini seed et
2. UserModuleAccess için user ve module alanlarında compound unique index oluştur
3. Yeni kullanıcı oluşturulduğunda rolüne göre otomatik modül erişimi ata (pre-save hook)
4. getUserAccessibleModules(userId) helper fonksiyonu ekle"
