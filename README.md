# 101 Okey Arena — Android + Online Multiplayer Starter

This is an original 101 Okey implementation starter inspired by familiar 101 Okey play patterns. It does not copy Fun 101 Okey branding, artwork, or proprietary UI assets.

## Architecture
- `server/`: Node.js + Express + Socket.IO authoritative game server.
- `client/`: responsive landscape-first browser client.
- `android-wrapper/`: Capacitor configuration for packaging the client as an Android app.

## Stage 3 updates
- Added server-validated one-tile processing onto an existing valid sequence/group. Select a tile, then tap the target meld.
- Added browser-local reconnect tokens to reclaim a seat after a temporary disconnect or reload.
- Added round-end penalty summary: unopened players score 202; opened players count remaining tile values; a real okey in hand counts 25. These are prototype house rules and must be confirmed before release.
- The hand ends as a draw when the wall is exhausted.

## Stage 2 updates
- Corrected false-joker identity: it represents the joker-face tile; it is not a free wildcard. The real okey tile is the wildcard.
- Indicator selection excludes false jokers.
- Server validates turn ownership, draw-before-discard, duplicate tile IDs, valid 101 opening, five-pair opening, and tile ownership.
- Opened sets are displayed on the table; the client lets players select tiles, group individual sets, then submit a 101 opening or five-pair opening.
- A player who empties their hand by discarding is recorded as the winner and the hand ends.
- Added automated rule tests (`cd server && npm test`).

## Game rules currently encoded
- 106 tiles: four colours × 1–13 × two copies, plus two false jokers.
- Four seats; 21 tiles per player, dealer/starting player gets 22.
- Indicator determines the joker (same colour, next number; 13 wraps to 1).
- Opening: at least 101 points in valid sets, or five pairs.
- Sequence sets and same-number groups are validated.
- Server is authoritative for turns and tile movement.

Important: house rules vary (notably 12-13-1 sequences, pair opening, penalty scoring, and tile-processing rules). Confirm the exact rules before public release. The current code treats 12-13-1 as valid only when explicitly enabled.

## Android landscape orientation
The web client shows a landscape-only prompt when the device is held vertically. After generating the native Android project with Capacitor, set the main activity orientation to `landscape` in `android/app/src/main/AndroidManifest.xml` (`android:screenOrientation="landscape"`) before building the APK.

## Run locally
1. Install Node.js 20+.
2. `cd server && npm install && npm start`
3. Open `client/index.html` through a local static server, or serve `client/` from your hosting.
4. Set `window.GAME_SERVER_URL` in `client/config.js` to your server URL.

For Android packaging:
1. Install Android Studio and a JDK supported by your Android Gradle Plugin.
2. In `android-wrapper`, run `npm install`.
3. Copy the built client into `android-wrapper/www/` (see `android-wrapper/README.md`).
4. Run `npx cap add android` once, then `npx cap sync android`, then `npx cap open android`.
5. Build a signed APK/AAB in Android Studio.

A public online game requires a deployed HTTPS/WSS server, persistent user accounts/database, moderation, abuse protection, monitoring, and load testing. This starter does not include production authentication, payments, persistent rankings, full rack manipulation, persistent account recovery across devices, or tournament-grade scoring. A real deployed server and device testing are still required; this ZIP is source code, not a signed APK.

## Stage 3 limitations
- Processing currently adds a single tile to an existing valid set; it does not reorder, split, or retrieve tiles from melds.
- Reconnect is browser-local; clearing storage or changing devices loses the token. Production needs authenticated accounts and durable storage.
- Penalties are prototype house rules (202 unopened; opened players count remaining tile values; real okey 25). Confirm preferred scoring before public release.

## 3D masa arayüzü güncellemesi
- Oyun masası mavi keçe yüzey, kareli oyun alanı, kalın ahşap çerçeve ve perspektifli katmanlarla yeniden tasarlandı.
- Üst oyuncu rafı, yan raflar, oyuncu isim panelleri, gösterge/okey alanı, atılan taş ve alt el rafı referans görselin yerleşim mantığına göre düzenlendi.
- Masa yatay ekran için tasarlandı; mevcut çevrimiçi oyun kontrolleri ve Socket.IO olayları korunmuştur.
- Bu güncelleme görsel arayüz uygulamasıdır; gerçek 3B model/WebGL değildir ve örnek görsellerdeki profil/coin simgeleri dekoratiftir.

## Taş rafı yerleşimi (referans görsele göre)
- Oyuncunun elindeki taşlar dağıtım sırasını korur; otomatik renge/sayıya göre sıralanmaz.
- Alt ahşap raf 16 sütunlu ızgara olarak düzenlenir: ilk 16 taş üst sırada, kalan taşlar ikinci sırada soldan devam eder.
- ÇİFT ve SERİ panelleri taş rafının sol ve sağ kenarına alındı.
- Taşların ölçüleri yatay ekran genişliğine göre ölçeklenir; seçilen taş yukarı kalkar.

## Referans görsele göre masa ve taş takozu düzeni
- Alt taş takozu 16 sütunlu sabit bir ızgara olarak düzenlendi: eldeki ilk 16 taş üst sıraya, kalan taşlar ikinci sıraya akar.
- Taşlar dağıtım/eldeki sıra ile gösterilir; otomatik renk-numara sıralaması yapılmaz.
- Her taşta krem-beyaz kabartmalı yüzey, renkli numara, alt oval kabartı ve yumuşak gölge bulunur.
- Ahşap takozun solunda ÇİFT, sağında SERİ paneli bulunur.
- Masa mavi kareli keçe, ahşap çerçeve, rakip rafları ve orta gösterge/atılan taş alanıyla referans yerleşime yaklaştırıldı.
- Bu, CSS ile hazırlanmış 2D arayüz/perspektif efektidir; gerçek 3D geometri veya WebGL değildir.


## 3D görsel katmanı (arayüz güvenli güncelleme)
- Masa keçesi, ahşap çerçeve, oyuncu panelleri, yan raflar, el takozu ve taşlara CSS perspektif, kabartma, parlama ve katmanlı gölge efektleri eklendi.
- Oyun mekaniği, Socket.IO olayları, DOM kimlikleri, taş kimlikleri, el sıralaması ve sunucu doğrulaması değiştirilmedi.
- Güncelleme yalnızca `client/style.css` dosyasına görsel katman ekler; istenirse bu CSS bölümü kaldırılarak önceki görünüm geri alınabilir.
- Bu gerçek zamanlı 3D motoru değildir; WebGL/Three.js kullanılmadan CSS 3D efektleriyle derinlik hissi sağlanır.

## GitHub Actions ile Android APK derleme
Bu depoda `.github/workflows/android-apk.yml` iş akışı bulunur. Dosyaları deponun kök dizinine yükledikten sonra GitHub > Actions > 101 Okey Arena Android APK > Run workflow yoluyla debug APK derlemesini başlatın. Başarılı derleme çıktısı workflow run sayfasındaki Artifacts bölümünde `101-Okey-Arena-debug-APK` adıyla görünür.

Bu çıktı debug APK'dır; mağaza dağıtımı için imzalı release APK/AAB değildir. Çevrim içi çok oyunculu oyun için `android-wrapper/www/config.js` içindeki `GAME_SERVER_URL` değerinin dağıtılmış HTTPS sunucu adresiyle değiştirilmesi ve sunucunun ayrıca yayınlanması gerekir.
