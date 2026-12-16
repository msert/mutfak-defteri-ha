# Mutfak defteri

Ev için tarif defteri: Instagram'dan tarif alma, alışveriş listesi ve pişirme kaydı.
Uygulamanın verisi Home Assistant yedeklerine girmez; kendi Google Drive yedeği vardır.

## 1. Kurulum

1. Home Assistant'ta **Ayarlar → Uygulamalar → Uygulama mağazası**, sağ üstteki üç nokta →
   **Depolar**. `https://github.com/msert/mutfak-defteri-ha` adresini ekle.
2. Sayfayı yenile; listede **Mutfak defteri** görünür. **Kur**'a bas (hazır imaj indirilir,
   Pi'de derleme yapılmaz), sonra **Başlat**. "Gözetim" (watchdog) açık kalsın.
3. 8000 portu başka bir uygulamada kullanılıyorsa **Yapılandırma → Ağ** bölümünden başka bir
   port seç (ör. 3131) ve kaydet.
4. **Web arayüzünü aç** ya da tarayıcıda `http://homeassistant.local:<port>` adresine git.

## 2. Güncelleme

Yeni sürüm çıkınca Home Assistant **Güncelle** düğmesini gösterir; tek tıkla güncellenir.
Veriler (`/data`) korunur.

## 3. Dışarıdan erişim (Tailscale)

Home Assistant'ın **Tailscale** uygulaması kuruluysa telefonda Tailscale açıkken
`http://<Pi'nin Tailscale adı ya da IP'si>:<port>` adresiyle girilir.

## 4. Uygulama içi ayarlar

Uygulamada **Ayarlar**:

- **Instagram hesapları:** yan hesapla tarayıcıda instagram.com'a gir, uygulamadaki adımlarla
  `sessionid` çerezini kopyalayıp yapıştır. Şifre saklanmaz. Birden çok hesap eklenebilir, biri
  engellenirse sıradaki kullanılır. Hesap eklenmezse girişsiz çekme denenir.
- **Yapay zekâ:** DeepSeek API anahtarını gir (platform.deepseek.com → API keys) ve aylık sınırı
  belirle.
- **Yedek · Google Drive:** aşağıdaki Google Cloud ayarından sonra bağlan.

## 5. Google Drive yedeği için Google Cloud ayarı (bir kerelik)

Uygulama Drive'da sadece kendi oluşturduğu "Mutfak defteri yedek" klasörünü görebilir
(`drive.file` yetkisi). Menü adları Google'ın arayüzü değiştikçe biraz farklı olabilir.

1. https://console.cloud.google.com adresinde yeni bir proje oluştur (ör. "Mutfak defteri").
2. **API'ler ve hizmetler → Kitaplık**'ta **Google Drive API**'yi bul ve **Etkinleştir**.
3. **Google Auth Platform** (ya da "OAuth izin ekranı"): kullanıcı türü **Harici**, uygulama adı,
   destek e-postası ve geliştirici e-postası olarak kendi adresini gir.
4. **Kitle** bölümünde uygulamayı **Yayınla** ("Üretimde" durumuna al). Test durumunda kalırsa
   Google bağlantıyı 7 günde bir düşürür ve uygulama "yeniden bağlanmalı" der.
5. **İstemciler → İstemci oluştur → Masaüstü uygulaması**. Çıkan **Client ID** ve
   **Client secret**'ı uygulamanın Ayarlar sayfasına gir.
6. **Google izin sayfasını aç**'a bas, kendi hesabınla izin ver. "Google bu uygulamayı
   doğrulamadı" uyarısında **Gelişmiş → devam et** de (uygulama senin kendi uygulaman).
7. "Bu siteye ulaşılamıyor" sayfası açılır; bu normal. Adres çubuğundaki adresin tamamını kopyala
   ve uygulamaya yapıştır, **Bağla**. İlk yedek hemen başlar.

## Geri yükleme

Drive'daki `yemek-<tarih>.sqlite3.gz` dosyası veritabanının tam kopyasıdır. Gerekirse açılıp
uygulamanın veri klasörüne `yemek.sqlite3` olarak konur; fotoğraflar `medya` klasöründedir.
(Tek tıkla geri yükleme henüz yok.)
