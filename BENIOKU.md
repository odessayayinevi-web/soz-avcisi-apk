# Söz Avcısı – Android ve iOS uygulaması

Bu klasör, oyunun telefon uygulaması projesidir (Capacitor).
Oyunun kendisi `www/index.html` dosyasındadır; internet olmadan da çalışır.

## Android APK (bilgisayara hiçbir şey kurmadan)

APK, GitHub'ın ücretsiz bulut sunucusunda otomatik derlenir.

1. github.com'da ücretsiz bir hesap açın, sağ üstten **New repository** deyin.
   Ad: `soz-avcisi`. **Create repository**'ye basın.
2. Açılan sayfada **uploading an existing file** bağlantısına tıklayın.
3. Bu ZIP'ten çıkardığınız klasörün **içindeki her şeyi** (`.github` klasörü dahil)
   sayfaya sürükleyip bırakın, **Commit changes**'e basın.
4. Üstteki **Actions** sekmesine geçin. "APK oluştur" işi kendiliğinden başlar
   (yaklaşık 5 dakika). Yeşil tik çıkınca işe tıklayın.
5. Sayfanın altındaki **Artifacts** bölümünden **SozAvcisi-APK**'yı indirin.
   İçinden `app-debug.apk` çıkar.
6. APK'yı telefona atın ve açın. Telefon "bilinmeyen kaynak" izni isterse verin.

> `.github` klasörü yüklenmezse: Actions sekmesinde **set up a workflow yourself**
> deyin, dosya adını `apk.yml` yapın, `.github/workflows/apk.yml` içeriğini yapıştırıp kaydedin.

## Android Studio ile (isteğe bağlı)

Node.js ve Android Studio kuruluysa klasörde:

    npm install
    npm run android
    npx cap open android

Android Studio açılınca **Build > Build APK(s)**.

## iPhone (iOS)

Apple, iPhone uygulamalarının yalnızca **Mac + Xcode** ile derlenmesine izin verir.
Telefona kalıcı kurmak ve App Store'a koymak için **Apple Developer** üyeliği gerekir.

Mac'te:

    npm install
    npm run ios
    npx cap open ios

Xcode'da kendi Apple hesabınızı **Signing & Capabilities** bölümünde seçip
iPhone'u kabloyla bağlayın ve ▶ ile çalıştırın.

Mac yoksa Codemagic gibi bulut derleme servisleri Apple Developer hesabıyla
iOS sürümünü derleyip TestFlight'a gönderebilir.

## Google Play'e koymak için

Play Store imzalı bir **AAB** dosyası ister. Android Studio'da
**Build > Generate Signed App Bundle** ile üretilir.
