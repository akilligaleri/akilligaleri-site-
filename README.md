# AkıllıGaleri — GitHub Pages web sitesi

Bu klasör, AkıllıGaleri için Türkçe ve İngilizce gizlilik politikası ve destek sayfalarını içerir.

## Yayınlamadan önce
1. `support/index.html` dosyasında `DESTEK_EPOSTA_ADRESINIZ` ifadesini kendi çalışan destek e-posta adresinizle değiştirin (iki dil bölümünde de).
2. Gizlilik politikasını uygulamanızın gerçek davranışıyla karşılaştırın. Özellikle analitik, reklam, çökme raporu, satın alma veya üçüncü taraf SDK kullanıyorsanız metni buna göre güncelleyin.
3. Fotoğrafların gerçekten yalnızca cihazda işlendiğini ve hiçbir fotoğraf içeriğinin/analiz verisinin sunucuya aktarılmadığını kod üzerinden doğrulayın.
4. Son güncelleme tarihini gerektiğinde değiştirin.

## GitHub Pages ile yayınlama
1. GitHub'da yeni bir public repository oluşturun. Örnek: `akilligaleri-site`
2. Bu ZIP içindeki `index.html`, `privacy/` ve `support/` öğelerini repository'nin kök dizinine yükleyin.
3. Repository → **Settings** → **Pages** bölümüne gidin.
4. **Build and deployment** altında **Deploy from a branch** seçin.
5. Branch olarak `main`, klasör olarak `/(root)` seçip **Save**'e basın.
6. GitHub'ın verdiği yayın URL'si açıldığında şu adresleri kontrol edin:
   - `https://KULLANICI_ADINIZ.github.io/akilligaleri-site/`
   - `https://KULLANICI_ADINIZ.github.io/akilligaleri-site/privacy/`
   - `https://KULLANICI_ADINIZ.github.io/akilligaleri-site/support/`

## App Store Connect
- Privacy Policy URL: `.../privacy/`
- Support URL: `.../support/`

GitHub Pages yayını bu dosyaları internete açar; repository'yi oluşturma ve Pages ayarlarını etkinleştirme işlemleri GitHub hesabınızda sizin tarafınızdan yapılmalıdır.
