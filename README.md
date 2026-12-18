# Son Gün – ücretsiz PWA prototipi

## Özellikler
- Türkçe arayüz
- Garanti, iade, fatura, abonelik ve diğer kayıt kategorileri
- Kayıt ekleme, düzenleme ve onaylı silme
- Kalan gün hesaplama; bugün, yaklaşan ve süresi geçen kayıtlar
- Kayıt arama ve sıralama
- JSON yedek dışa aktarma / içe aktarma
- Service worker ile çevrimdışı önbellek

## Ücretsiz yayınlama (GitHub Pages)
1. GitHub'da ücretsiz hesap açın.
2. Yeni bir public repository oluşturun (ör. `son-gun`).
3. Bu klasördeki dosyaların tamamını repository'nin ana dizinine yükleyin.
4. Repository > Settings > Pages bölümünde `Deploy from a branch`, `main` ve `/ (root)` seçin.
5. Kaydedin. GitHub Pages bir `https://...github.io/son-gun/` adresi üretir.
6. iPhone Safari'de bu adresi açın > Paylaş > Ana Ekrana Ekle.

## Önemli sınırlamalar
- Bu prototip verileri yalnızca kullanıldığı tarayıcının localStorage alanında saklar. Tarayıcı verisi silinirse kayıtlar kaybolabilir; Ayarlar bölümünden JSON yedeği alın.
- Bu sürümde güvenilir arka plan / push bildirimi yoktur. Tarihler uygulama açıldığında hesaplanır.
- App Store'da yayınlanan yerel iOS uygulaması değildir; ana ekrana eklenebilen web uygulamasıdır.
- Hassas belge/fatura görselleri veya kişisel veriler eklenmemelidir; bulut yedekleme ve hesap sistemi yoktur.
