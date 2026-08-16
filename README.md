# Halil Palta - Kişisel Web Sitesi

HTML5 UP "Read Only" temasından uyarlanmış tek sayfalık kişisel tanıtım sitesi.

## GitHub Pages ile Yayınlama

1. GitHub'da yeni bir repo oluşturun (örn. `halil-palta.github.io` — bu isimde bir repo kullanıcı adınızla eşleşirse site doğrudan `https://kullaniciadi.github.io` adresinde yayınlanır. Farklı bir isim kullanırsanız site `https://kullaniciadi.github.io/repo-adi` adresinde yayınlanır).
2. Bu klasördeki tüm dosyaları (index.html, assets/, images/) reponun kök dizinine yükleyin:
   ```bash
   git init
   git add .
   git commit -m "İlk yayın"
   git branch -M main
   git remote add origin https://github.com/KULLANICI_ADINIZ/REPO_ADINIZ.git
   git push -u origin main
   ```
3. GitHub'da repo sayfasında **Settings > Pages** bölümüne gidin.
4. "Source" kısmından **Deploy from a branch** seçin, branch olarak **main** ve klasör olarak **/(root)** seçip kaydedin.
5. Birkaç dakika içinde siteniz `https://KULLANICI_ADINIZ.github.io/REPO_ADINIZ/` adresinde yayında olacaktır.

## Not: İletişim Formu

Site tamamen statik olduğu için (GitHub Pages backend/sunucu çalıştırmaz) sayfadaki iletişim formu şu an herhangi bir yere veri göndermiyor. Formun gerçekten e-posta göndermesini isterseniz [Formspree](https://formspree.io) gibi ücretsiz bir servise kaydolup `<form method="post" action="#">` satırındaki `action="#"` kısmını Formspree'nin size verdiği URL ile değiştirmeniz yeterli. E-posta ve telefon linkleri (mailto: / tel:) zaten çalışır durumda.

## Değiştirmek İsteyebilecekleriniz

- `images/avatar.jpg` — profil fotoğrafınızla değiştirin
- `images/banner.jpg`, `pic01.jpg`, `pic02.jpg`, `pic03.jpg` — kendi görselleriniz
- `index.html` içindeki metinler
