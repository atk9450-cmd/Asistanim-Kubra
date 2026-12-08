# Asistanım – Kübra (Android WebView)

Premium görünümlü, cihaz içinde çalışan kişisel asistan prototipi.

## Bu paketteki modüller
- Ana ekran ve hızlı erişim
- Kübra adıyla kişisel asistan arayüzü
- Türkçe sesli okuma: Android'in yerel TextToSpeech motorunu kullanır; ayarlardan cihazda bulunan Türkçe sesler arasından seçim yapılabilir. Kadın sesi, cihazda kadın Türkçe ses paketi kurulu olmasına bağlıdır.
- Sesli komut / konuşmayı metne çevirme: Android WebView ve cihaz desteğine bağlıdır.
- Finans gelir/gider kayıtları
- Aile ve okul notları
- Çocuk ödev listesi
- Çocuk öğretmeni: okuma, yazma, matematik alıştırmaları ve ödev fotoğrafı seçme/önizleme
- Araç yakıt kayıtları ve tüketim hesabı
- Takvim ve hatırlatıcı kayıtları
- Şirket / iş notları
- Akıllı ev bağlantı alanı
- Dosya seçme ve dosya listesi
- Ayarlar: asistan adı, çocuk adı/sınıfı, ses ve konuşma hızı; kayıtları tek tek düzenleme/silme, grupları temizleme, tüm verileri sıfırlama, yedek alma/yükleme

## Önemli işlev sınırları
Bu sürümde yerel kayıtlar, arayüz, alıştırmalar, Android TTS köprüsü, ses tercihi ve kayıt yönetimi vardır. Gerçek AI sohbeti, fotoğraftaki yazıyı OCR ile okuma ve AI ile çözme için güvenli bir sunucu/API bağlantısı henüz yapılandırılmamıştır. AI servis anahtarı APK içine gömülmemelidir. Akıllı ev ve sistem bildirimleri için de ilgili servis/cihaz entegrasyonları gerekir. Bu özellikler tamamlanmış gibi sunulmaz.

## APK oluşturma
- Android Studio (Giraffe veya üzeri)
- JDK 17
- Android SDK Platform 35
- Projeyi Android Studio ile açın, Gradle senkronizasyonunu tamamlayın.
- Build > Build Bundle(s) / APK(s) > Build APK(s)

Min SDK 23, compile SDK 35, Android Gradle Plugin 8.7.3.
