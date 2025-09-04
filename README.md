# Cloux Soft - Yazılım Şirketi Web Sitesi

Bu proje, Cloux Soft yazılım şirketi için ikas.com tarzında modern bir web sitesidir. E-ticaret paketleri, yazılım çözümleri ve profesyonel hizmetler sunan şirketler için tasarlanmıştır.

## 🚀 Özellikler

- **Modern ve Responsive Tasarım**: Tüm cihazlarda mükemmel görünüm
- **E-ticaret Paketleri**: Başlangıç, Profesyonel ve Enterprise paketleri
- **Animasyonlar**: Framer Motion ile smooth animasyonlar
- **SEO Optimizasyonu**: Arama motorları için optimize edilmiş
- **İletişim Formu**: Müşteri iletişimi için gelişmiş form
- **Müşteri Yorumları**: Gerçek müşteri deneyimleri
- **Özellikler Bölümü**: Şirket hizmetlerinin detaylı açıklaması
- **Modern UI/UX**: Tailwind CSS ile tasarlanmış

## 🛠️ Teknolojiler

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Fonts**: Inter (Google Fonts)
- **Build Tool**: Next.js App Router

## 📦 Kurulum

### Gereksinimler

- Node.js 18+ 
- npm veya yarn

### Adımlar

1. **Projeyi klonlayın**
```bash
git clone <repository-url>
cd cloux-soft-site2
```

2. **Bağımlılıkları yükleyin**
```bash
npm install
# veya
yarn install
```

3. **Geliştirme sunucusunu başlatın**
```bash
npm run dev
# veya
yarn dev
```

4. **Tarayıcıda açın**
```
http://localhost:3000
```

## 🏗️ Proje Yapısı

```
cloux-soft-site2/
├── app/                    # Next.js App Router
│   ├── globals.css        # Global stiller
│   ├── layout.tsx         # Ana layout
│   └── page.tsx           # Ana sayfa
├── components/             # React bileşenleri
│   ├── Header.tsx         # Navigasyon header
│   ├── Hero.tsx           # Ana hero section
│   ├── Packages.tsx       # Paketler bölümü
│   ├── Features.tsx       # Özellikler bölümü
│   ├── Testimonials.tsx   # Müşteri yorumları
│   ├── Contact.tsx        # İletişim formu
│   └── Footer.tsx         # Footer
├── public/                 # Statik dosyalar
├── package.json            # Proje bağımlılıkları
├── tailwind.config.js      # Tailwind konfigürasyonu
├── tsconfig.json           # TypeScript konfigürasyonu
└── README.md               # Bu dosya
```

## 🎨 Bileşenler

### Header
- Responsive navigasyon menüsü
- Logo ve marka kimliği
- Giriş yap ve paket seç butonları
- Mobil uyumlu hamburger menü

### Hero Section
- Etkileyici başlık ve açıklama
- Çağrı butonları (Demo, Nasıl Çalışır)
- Dashboard mockup görseli
- Güvenlik ve performans göstergeleri

### Paketler
- 3 farklı paket seviyesi
- Detaylı özellik listesi
- Fiyatlandırma bilgileri
- Popüler paket vurgusu

### Özellikler
- 8 ana özellik kartı
- İstatistikler bölümü
- CTA (Call to Action) bölümü
- Hover efektleri

### Müşteri Yorumları
- Gerçek müşteri deneyimleri
- 5 yıldızlı değerlendirmeler
- Başarı hikayeleri
- Şirket istatistikleri

### İletişim
- Detaylı iletişim formu
- Şirket bilgileri
- Hızlı iletişim butonları
- Form validasyonu

### Footer
- Şirket bilgileri
- Hizmet linkleri
- Sosyal medya linkleri
- Newsletter aboneliği
- Yasal linkler

## 🚀 Build ve Deploy

### Production Build
```bash
npm run build
npm start
```

### Export (Static)
```bash
npm run build
npm run export
```

## 📱 Responsive Tasarım

- **Mobile First**: Mobil cihazlar öncelikli tasarım
- **Breakpoints**: sm, md, lg, xl ekran boyutları
- **Touch Friendly**: Dokunmatik cihazlar için optimize
- **Performance**: Hızlı yükleme süreleri

## 🎯 SEO Özellikleri

- Semantic HTML yapısı
- Meta tags ve açıklamalar
- Structured data hazırlığı
- Performance optimizasyonu
- Accessibility standartları

## 🔧 Özelleştirme

### Renkler
`tailwind.config.js` dosyasında primary ve secondary renkleri değiştirebilirsiniz:

```javascript
colors: {
  primary: {
    50: '#eff6ff',
    500: '#3b82f6',
    600: '#2563eb',
    // ...
  }
}
```

### İçerik
Her bileşenin içeriğini `components/` klasöründeki dosyalarda düzenleyebilirsiniz.

### Paketler
`components/Packages.tsx` dosyasında paket bilgilerini güncelleyebilirsiniz.

## 📞 Destek

Herhangi bir sorun yaşarsanız:

- **E-posta**: info@clouxsoft.com
- **Telefon**: +90 (212) 555 0123
- **Adres**: İstanbul, Türkiye

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/AmazingFeature`)
3. Commit yapın (`git commit -m 'Add some AmazingFeature'`)
4. Push yapın (`git push origin feature/AmazingFeature`)
5. Pull Request oluşturun

## 📈 Gelecek Özellikler

- [ ] Blog sistemi
- [ ] Admin paneli
- [ ] Çoklu dil desteği
- [ ] Dark mode
- [ ] PWA desteği
- [ ] Analytics entegrasyonu
- [ ] Chat bot entegrasyonu

---

**Cloux Soft** - İşinizi dijital dünyada büyütün! 🚀
