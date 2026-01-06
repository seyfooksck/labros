# Prompt 3: Kullanıcı Yönetimi ve Yetkilendirme

## Amaç
Kullanıcı yönetimi, rol tabanlı yetkilendirme, modül erişim kontrolü ve şifre yönetimi sistemini oluştur.

## Özellikler

### Kullanıcı İşlemleri
- Kullanıcı oluşturma
- Kullanıcı düzenleme
- Kullanıcı silme (soft delete)
- Kullanıcı listeleme ve arama
- Kullanıcı aktivasyon/deaktivasyon

### Rol Yönetimi
- Rol oluşturma
- Rol düzenleme
- Rol silme
- Rol-izin ataması
- Rol-modül erişim ataması

### Varsayılan Roller ve Modül Erişimleri
1. **Süper Admin**: Tüm yetkiler, TÜM MODÜLLER (Teklif, Numune, Lab, Rapor)
2. **Yönetici**: Kullanıcı yönetimi hariç tüm yetkiler, TÜM MODÜLLER
3. **Laboratuvar Sorumlusu**: Numune ve test yönetimi - MODÜLLER: Numune, Lab, Rapor
4. **Laboratuvar Teknisyeni**: Sadece atanan testlere sonuç girişi - MODÜLLER: Lab
5. **Teklif Uzmanı**: Firma ve teklif yönetimi - MODÜLLER: Teklif
6. **Numune Kabul Personeli**: Numune kabul işlemleri - MODÜLLER: Numune
7. **Raporlama Uzmanı**: Sadece okuma ve rapor oluşturma - MODÜLLER: Rapor

### Modül Erişim Yönetimi
- Kullanıcı bazlı modül atama
- Rol bazlı varsayılan modül erişimleri
- Modül erişim geçmişi
- Aktif/pasif modül kontrolü

### Şifre Yönetimi
- Şifre hashleme (bcrypt)
- Şifre değiştirme
- Şifre sıfırlama
- Şifre politikası (min 8 karakter, büyük/küçük harf, rakam)

### Oturum Yönetimi
- Login/Logout
- Oturum timeout
- Çoklu oturum kontrolü
- Aktif modül bilgisi oturumda tutma

## Prompt
"Node.js ile kullanıcı ve modül erişim yönetimi sistemi oluştur:
1. bcrypt ile şifre hashleme servisi
2. JWT veya session tabanlı authentication
3. Rol tabanlı yetkilendirme middleware'i
4. Kullanıcı CRUD operasyonları için servisler
5. Rol ve izin yönetimi servisleri
6. **Modül erişim yönetimi servisleri**:
   - getUserModules(userId): Kullanıcının erişebileceği modülleri getir
   - assignModuleToUser(userId, moduleCode): Kullanıcıya modül ata
   - removeModuleFromUser(userId, moduleCode): Kullanıcıdan modül kaldır
   - getModuleUsers(moduleCode): Bir modüle erişimi olan kullanıcıları getir
7. Login/logout işlemleri (login sonrası erişilebilir modül listesi döndür)
8. Electron renderer için:
   - Login sayfası
   - Kullanıcı yönetim arayüzü (Bootstrap)
   - **Modül erişim atama arayüzü** (checkbox matrix)
   - Rol-modül ilişkilendirme arayüzü
9. Her işlem için aktivite loglama"
