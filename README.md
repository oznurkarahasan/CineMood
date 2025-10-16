# CineMood

CineMood; film/dizi keşfi, kişisel liste yönetimi, türlere göre öneriler ve TMDB entegrasyonu sunan basit bir web uygulamasıdır. PHP ile yazılmış backend uçları ve statik HTML/JS arayüzü içerir. Veriler PostgreSQL üzerinde saklanır.

## Özellikler

- Kullanıcı kayıt, giriş, şifre sıfırlama ve doğrulama akışları
- TMDB tabanlı film/dizi arama, popülerler, detaylar ve posterler
- Türlere göre film/dizi filtreleme ve öneri sayfası
- Kişisel listeye film ekleme/silme/güncelleme
- Hesap bilgileri görüntüleme ve güncelleme
- Basit dashboard ve birden fazla arayüz sayfası

## Proje Yapısı

```
CineMood/
├─ anasayfa.html
├─ index.html, login.html, register.html, ... (çeşitli sayfalar)
├─ js/
│  └─ main.js
├─ css/
│  ├─ style.css
│  ├─ profile.css
│  └─ recommendations.css
├─ php/
│  ├─ add_movie.php, delete_movie.php, update_movie.php
│  ├─ get_movies.php, get_modes.php, get_recommendations.php
│  ├─ login.php, register.php, forgot-password.php, reset-password.php, verify-code.php
│  ├─ myaccount.php, update_name.php, delete_account.php
│  ├─ TMDB.php      (TMDB API istemcisi)
│  ├─ config.php    (yapılandırma – gizli anahtarları burada paylaşmayın)
│  └─ db.php        (veritabanı bağlantısı örneği)
├─ sql/
│  ├─ create_users_table.sql
│  ├─ create_account_table.sql
│  └─ create_password_resets_table.sql
└─ dataset/
   ├─ netflix_titles.csv
   └─ updated_netflix_titles.csv
```

## Gereksinimler

- PHP 8.0+ (curl uzantısı etkin)
- PostgreSQL 13+
- Bir TMDB API anahtarı
- İsteğe bağlı: Apache/Nginx veya PHP dahili sunucu

## Kurulum

1. Depoyu indirin veya kopyalayın

- Bu klasör yapısını `D:\CineMood\CineMood` altında tutun ya da kendi dizininize yerleştirin.

2. Veritabanını hazırlayın (PostgreSQL)

- Yeni bir veritabanı oluşturun (ör. `db_cinemood`).
- `CineMood/sql/` içindeki SQL dosyalarını sırasıyla uygulayın:
  - `create_users_table.sql`
  - `create_account_table.sql`
  - `create_password_resets_table.sql`

3. Yapılandırma değerlerini tanımlayın

- API anahtarı ve veritabanı bilgileri gizli tutulmalıdır. Anahtarları depoya koymayın.
- Basit başlangıç için `CineMood/php/config.php` içinde TMDB anahtarını tanımlayabilir, `CineMood/php/db.php` içinde PostgreSQL bilgilerini ayarlayabilirsiniz.
- Daha güvenli yaklaşım: ortam değişkenleri kullanın ve `config.php`/`db.php` içinde bunları okuyun. Örnek `.env` şablonu:

```
# .env (örnek – bu dosyayı versiyon kontrolüne eklemeyin)
TMDB_API_KEY=YOUR_TMDB_KEY
DB_HOST=localhost
DB_NAME=db_cinemood
DB_USER=postgres
DB_PASS=change_me
```

- Ortam değişkenlerini Windows için PowerShell ile oturum bazlı set edebilirsiniz:

```powershell
$env:TMDB_API_KEY="YOUR_TMDB_KEY"
$env:DB_HOST="localhost"
$env:DB_NAME="db_cinemood"
$env:DB_USER="postgres"
$env:DB_PASS="change_me"
```

4. Uygulamayı çalıştırın

- PHP dahili sunucu ile:

```powershell
cd D:\CineMood\CineMood
php -S localhost:8000 -t .
```

- Ardından tarayıcıda `http://localhost:8000/index.html` adresine gidin.
- Alternatif olarak Apache/Nginx yapılandırmasıyla `CineMood` klasörünü web kökü olarak sunabilirsiniz.

## Backend Uçları (seçme)

- `php/login.php`, `php/register.php`, `php/forgot-password.php`, `php/reset-password.php`, `php/verify-code.php`
- `php/get_movies.php`, `php/add_movie.php`, `php/update_movie.php`, `php/delete_movie.php`
- `php/get_recommendations.php`, `php/get_modes.php`
- `php/myaccount.php`, `php/update_name.php`, `php/delete_account.php`
- `php/TMDB.php` TMDB API istemcisi (arama, popülerler, detaylar, türler vs.)

Not: Bu uçlar doğrudan çağrılabilir PHP uçlarıdır. Girdi doğrulama, hata yönetimi ve yetkilendirme kurallarınızı gereksinimlerinize göre güçlendirin.

## Güvenlik ve Gizlilik

- API anahtarlarınızı ve veritabanı parolalarınızı asla depo içinde düz metin olarak paylaşmayın.
- `config.php` ve `db.php` içinde gizli bilgileri ortam değişkenlerinden okuyacak şekilde düzenlemeniz önerilir.
- Üretimde `display_errors` kapalı olmalı, hatalar log dosyalarına yazılmalıdır.

## SSS / Sorun Giderme

- Bağlantı hatası: `db.php` içindeki host, veritabanı adı, kullanıcı ve parola değerlerini kontrol edin. PostgreSQL servisinin çalıştığını doğrulayın.
- TMDB isteği hatası: Geçerli bir `TMDB_API_KEY` kullanıldığından ve sunucunun dış ağa erişebildiğinden emin olun. `curl` etkin olmalı.
- Boş sonuçlar: Dil parametreleri nedeniyle sonuçlar boş dönebilir; İngilizce sonuçları yedek olarak kullanabilirsiniz (kodda örneklenmiştir).

## Lisans

Bu proje eğitim ve demo amaçlıdır. Kullanılan veri setleri ve üçüncü parti API’ler ilgili lisanslarına tabidir.

## Bazı Sayfalar

Aşağıda `docs` klasöründen bazı ekran görüntüleri yer almaktadır:

![Uygulama Görseli 1](docs/image.png)

![Uygulama Görseli 2](docs/image2.png)

![Uygulama Görseli 3](docs/image3.png)

![Uygulama Görseli 4](docs/image4.png)

![Uygulama Görseli 5](docs/image5.png)

![Uygulama Görseli 6](docs/image6.png)
