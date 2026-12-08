# Gol Kralı — Web sürümü

Bu klasör Chrome ve diğer modern tarayıcılarda çalışacak statik web sürümüdür.

## İnternette yayınlama (ücretsiz GitHub Pages)

1. GitHub hesabına girip **New repository** ile `gol-krali` adında bir depo oluştur. Depoyu **Public** seç.
2. Bu ZIP dosyasını bilgisayarında/telefonunda çıkar.
3. Depoda **Add file → Upload files** seçeneğiyle bu klasördeki üç dosyanın tamamını yükle:
   - `index.html`
   - `icon-only.png`
   - `manifest.webmanifest`
4. **Commit changes** ile kaydet.
5. Depoda **Settings → Pages** bölümüne gir.
6. **Build and deployment** altında **Deploy from a branch** seç.
7. Branch olarak **main**, klasör olarak **/(root)** seçip **Save** de.
8. Birkaç dakika sonra GitHub Pages sana `https://KULLANICI-ADIN.github.io/gol-krali/` biçiminde bir adres verir. Bu adresi herkese gönderebilirsin.

## Önemli

- Bu sürüm tarayıcıda oynanabilen tek oyunculu/yerel oyun sürümüdür.
- Kaydedilen ilerleme ve ayarlar oyuncunun kendi tarayıcısında tutulur; farklı cihazlar arasında otomatik senkronize olmaz.
- Kaynak projedeki online oda, arkadaşlar, hızlı eşleşme ve skor tablosu özellikleri çalışan bir sunucuya bağlı olmadığı için bu web sürümünde gerçek çevrimiçi çok oyunculu özellik olarak çalışmaz.
- Yayınlamadan önce oyunu `index.html` dosyasına çift tıklayarak yerelde açıp temel menüleri kontrol edebilirsin. Bazı tarayıcı özellikleri yalnızca HTTPS üzerinde tam çalışır; GitHub Pages HTTPS sağlar.
- Depoyu Public yaparsan yüklediğin kaynak dosyalar da herkes tarafından görülebilir. Bu pakette özel anahtar veya parola bulunmuyor.
