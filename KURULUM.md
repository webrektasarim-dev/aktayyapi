# Aktay Yapı Web Sitesi - Kurulum Rehberi

## 📋 Gereksinimler

Bu web sitesi statik bir HTML/CSS/JS projesidir ve herhangi bir sunucu kurulumu gerektirmez.

### Minimum Gereksinimler:
- Modern bir web tarayıcısı (Chrome, Firefox, Safari, Edge)
- Metin editörü (VS Code, Sublime Text, Notepad++ vb.)

## 🚀 Hızlı Başlangıç

### 1. Dosyaları İndirin
Tüm proje dosyalarını bilgisayarınıza indirin veya klonlayın.

### 2. Tarayıcıda Açın
`index.html` dosyasını çift tıklayarak tarayıcınızda açın.

### 3. Yerel Sunucu ile Çalıştırma (Opsiyonel)

#### VS Code ile Live Server:
1. VS Code'da projeyi açın
2. Live Server eklentisini yükleyin
3. `index.html` dosyasına sağ tıklayın
4. "Open with Live Server" seçeneğini seçin

#### Python ile:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Tarayıcınızda `http://localhost:8000` adresini açın.

#### Node.js ile:
```bash
# http-server yükleyin (bir kere)
npm install -g http-server

# Sunucuyu başlatın
http-server -p 8000
```

## 🎨 Özelleştirme

### 1. İçerik Değişiklikleri

#### İletişim Bilgileri:
`index.html` dosyasında aşağıdaki bilgileri arayın ve değiştirin:
- Telefon: `0533 353 08 54`
- E-posta: `info@aktayyapi.com`
- Adres: `İstanbul, Türkiye`

#### WhatsApp Bağlantısı:
```html
<a href="https://wa.me/905333530854" ...>
```
Telefon numarasını güncelleyin (90 ülke kodu ile başlayarak).

### 2. Stil Değişiklikleri

`css/style.css` dosyasında renkleri özelleştirin:

```css
:root {
    --primary-color: #ff6b35;     /* Ana renk */
    --secondary-color: #2c3e50;   /* İkincil renk */
    --accent-color: #f7b731;      /* Vurgu rengi */
}
```

### 3. Görsel Değişiklikleri

#### Yöntem 1: URL'leri Değiştirme
`index.html` dosyasında Unsplash URL'lerini kendi görsellerinizle değiştirin.

#### Yöntem 2: Yerel Görseller
1. Proje klasöründe `images` klasörü oluşturun
2. Görsellerinizi bu klasöre ekleyin
3. HTML'de URL'leri güncelleyin:
```html
<img src="images/hizmet-1.jpg" alt="Hizmet">
```

### 4. Sosyal Medya Bağlantıları

Footer bölümündeki sosyal medya linklerini güncelleyin:
```html
<a href="https://facebook.com/aktayyapi">...</a>
<a href="https://instagram.com/aktayyapi">...</a>
```

## 📱 Form İşlevselliği

Şu anda form verileri console'a yazılmaktadır. Gerçek bir backend eklemek için:

### Backend Ekleme Seçenekleri:

#### 1. FormSpree (En Kolay):
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

#### 2. EmailJS:
```javascript
emailjs.send("service_id", "template_id", formData)
```

#### 3. PHP Backend:
```php
<?php
// contact.php
$name = $_POST['name'];
$email = $_POST['email'];
// E-posta gönderimi...
?>
```

## 🌐 Yayınlama

### 1. GitHub Pages (Ücretsiz):
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/aktayyapi.git
git push -u origin main
```
GitHub'da Settings > Pages'dan yayınlayın.

### 2. Netlify (Ücretsiz):
1. [Netlify](https://netlify.com) hesabı oluşturun
2. Proje klasörünü sürükle-bırak ile yükleyin
3. Otomatik olarak yayınlanır

### 3. Vercel (Ücretsiz):
```bash
npm i -g vercel
vercel
```

### 4. Klasik Hosting:
1. cPanel veya FTP ile bağlanın
2. Tüm dosyaları `public_html` klasörüne yükleyin
3. Domain'i ayarlayın

## 🔧 Sorun Giderme

### Problem: Stiller yüklenmiyor
**Çözüm:** Dosya yollarını kontrol edin:
```html
<link rel="stylesheet" href="css/style.css">
```

### Problem: JavaScript çalışmıyor
**Çözüm:** Console'u açın (F12) ve hata mesajlarını kontrol edin.

### Problem: Görseller görünmüyor
**Çözüm:** 
- URL'lerin doğru olduğunu kontrol edin
- İnternet bağlantınızı kontrol edin (Unsplash görselleri için)

### Problem: Responsive görünmüyor
**Çözüm:** Meta viewport tag'ini kontrol edin:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 📊 SEO Optimizasyonu

### 1. Meta Tag'leri Güncelleyin:
```html
<title>Aktay Yapı - İnşaat ve Dekorasyon</title>
<meta name="description" content="...">
<meta name="keywords" content="...">
```

### 2. Google Analytics Ekleyin:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
```

### 3. Sitemap Güncelleyin:
`sitemap.xml` dosyasındaki URL'leri gerçek domain'inizle değiştirin.

### 4. robots.txt Güncelleyin:
```
Sitemap: https://www.sizindomain.com/sitemap.xml
```

## 🔐 Güvenlik

### 1. HTTPS Kullanın
Hosting sağlayıcınızdan SSL sertifikası alın.

### 2. Form Güvenliği
Backend eklerseniz CSRF koruması ekleyin.

### 3. Headers
Güvenlik başlıklarını ekleyin:
```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
```

## 📞 Destek

Sorunlarınız için:
- **E-posta:** info@aktayyapi.com
- **Telefon:** 0533 353 08 54

## 🎯 Performans İpuçları

1. **Görselleri Optimize Edin:** TinyPNG, ImageOptim kullanın
2. **CSS/JS Minify Edin:** Production'da minified versiyon kullanın
3. **CDN Kullanın:** Font Awesome, Google Fonts CDN'den yükleniyor
4. **Caching Ekleyin:** .htaccess veya hosting ayarlarıyla
5. **Lazy Loading:** Görseller için lazy loading aktif

## ✅ Checklist

Yayınlamadan önce kontrol edin:

- [ ] Tüm iletişim bilgileri güncellendi
- [ ] Sosyal medya linkleri eklendi
- [ ] Görseller yüklendi ve optimize edildi
- [ ] Form backend'e bağlandı
- [ ] Tüm sayfalar test edildi
- [ ] Mobil görünüm kontrol edildi
- [ ] SEO meta tag'leri eklendi
- [ ] Google Analytics eklendi
- [ ] SSL sertifikası kuruldu
- [ ] Domain bağlandı

## 🚀 Sonraki Adımlar

1. ✅ Web sitesi tamamlandı
2. 📝 İçerikleri özelleştirin
3. 🎨 Görselleri güncelleyin
4. 🌐 Domain alın
5. 🚀 Yayınlayın
6. 📊 Google Analytics ekleyin
7. 💼 Google My Business oluşturun
8. 📱 Sosyal medya hesaplarını bağlayın

---

**İyi çalışmalar! 🎉**


