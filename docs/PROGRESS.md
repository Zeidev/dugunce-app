# Düğünce — İlerleme Durumu

**Son güncelleme:** 2026-12-02 — testler ve canlı uçlar yeniden ölçüldü (bkz. "Doğrulama").
**Bu dosya tek doğruluk kaynağıdır.** Bir aşama kapandığında burayı güncelle; ayrıntı için ilgili `STAGE-*.md` dosyasına bak.

---

## Özet tablo

| Aşama | Kapsam | Durum | Test (o günkü toplam) |
|---|---|---|---|
| 1 | Altyapı, serv00, PostgreSQL, deploy | ✅ | — |
| 2 | Auth (magic link, JWT, refresh) | ✅ | — |
| 3 | Bütçe, taksit, para aritmetiği | ✅ | — |
| 4 | Davetli + RSVP + davetiye token'ı | ✅ | 608 |
| 5 | Yardımcı, görev, mesajlaşma | ✅ | 820 |
| **5.5** | **Yardımcı oturumu + token TTL** | **✅ canlıda** | **848** |
| 2.5 | Satın alma (Play Billing / StoreKit 2) | ⬜ planlanmadı | — |
| 6 | Görev fotoğrafları (R2) | ⬜ planlanmadı | — |
| 6.5 | Mobil uygulama (KMP) | ✅ **tamamlandı** (2026-11-02) | 76 → **231** |
| 6.6 | Davetiye şablonları + davetli ayarları | ✅ (2026-11-03 / 11-05) | — |
| 6.7 | Mobil push (Android FCM) | ✅ (2026-11-05) | — |
| 7 | Admin paneli | ✅ (2026-11-05) | 137 |
| 8 | Yayın öncesi güvenlik denetimi | ⬜ planlanmadı | — |

> Test sütunu, aşama kapandığında ölçülen toplamdır. Güncel ölçüm aşağıda.

**Backend:** 79 kaynak dosya (16.062 satır) + 104 test dosyası (17.534 satır).
**1337 test: 1324 geçiyor, 12 atlanıyor** (DB gerektirenler). Tek "başarısız" test
`dist/` yokluğundan kaynaklanıyordu — CI build'i testten önce çalıştırıyor;
`npm run build` sonrası 4/4 geçti. Typecheck ve build temiz (2026-12-02 ölçümü).
**CI:** `backend-ci` ✅, `mobile-ci` ✅ (Android, 1m7s), `deploy-backend` ✅ (elle tetiklenir).
> CI durumu son koşudan devralınan kayıttır; 2026-12-02 turunda workflow'lar
> yeniden koşulmadı.
**iOS:** `mobile-ios` ayrı ve elle tetiklenir — macOS runner kapasitesi kısıtlı olduğu için
her push'ta çalıştırmak kırmızı job üretiyordu (`gh workflow run mobile-ios.yml`).

---

## Canlı ortam (doğrulanmış)

| Bileşen | URL | Durum (2026-12-02) |
|---|---|---|
| API | `https://api.dugunce.com.tr` | ✅ `/health/deep` → `{"status":"ok","app":"dugunce-api","db":"ok"}` |
| Tanıtım sayfası | `https://dugunce.com.tr/` | ✅ 200 |
| Davetiye sayfası | `https://dugunce.com.tr/d` | ✅ 308 → `/d/` → 200 |
| Yardımcı PWA | `https://dugunce.com.tr/h` | ✅ 308 → `/h/` → 200, oturum tabanlı sürüm canlıda |
| Giriş onay sayfası | `https://dugunce.com.tr/auth/` | ✅ 200 |
| Admin SPA | `https://dugunce.com.tr/spa/` | ✅ 200 |
| PostgreSQL | serv00 (yalnız SSH tüneli) | ⚠️ bu turda ölçülmedi — hangi migration'ın uygulandığı doğrulanmalı |

**Deploy:** ✅ **otomatik.** `deploy-backend` workflow'u elle tetiklenir
(`gh workflow run deploy-backend.yml -f confirm=deploy`), onay kapısı + build +
rsync + `npm ci` + migration + restart + `/health/deep` kontrolü yapar.
Son doğrulanmış koşu: `41488084722` ✅ (36 sn).

Repo secret'ları: `SERV00_HOST`, `SERV00_USER`, `SERV00_DOMAIN`, `SERV00_SSH_KEY`.
Environment: `production`. Yedekler sunucuda `/tmp/dist-backup-*.tgz` (son 5).

---

## Mobil uygulama — gerçek durum

### Durum: ✅ tamamlandı (2026-11-02/03)

| Ölçüm | Değer |
|---|---|
| Kotlin satırı | **17.704** (üretim + test) |
| Ekran | **29** `Screen` enum değeri, hepsi bağlı |
| Test | **231** test, 0 hata, 0 atlanan (2026-12-02: `:composeApp:testDebugUnitTest`, 4 dk 23 sn) |
| Backend desteği | kategori + kart + arama + sayfalama uçları eklendi |
| APK | `mobile-ci` ✅ (bu makinede APK derlenmedi) |
| CI | testler + APK her push'ta |

**Kapatılan kritik kusur:** DTO'lar snake_case `@SerialName` bekliyordu, backend
camelCase döndürüyor — `coupleNames` boş geliyordu. `DtoContractTest` bunu
kilitledi: her DTO gerçek backend JSON'u ile çözülüyor.

**Testlerin yakaladığı 3 gerçek bug:**
1. `Money.parseToKurus("12.000")` noktayı ondalık sanıyordu → binlik/ondalık ayrımı eklendi
2. `encodeUrl` Türkçe harfleri kodlamıyordu (`isLetterOrDigit` ş/ğ/ı için true) → ASCII'ye kısıtlandı
3. DTO testi üretimden farklı `Json` yapılandırması kullanıyordu → üretimle eşitlendi

**Okumayla bulunan 2 işlev boşluğu (testler değil, kod denetimi):**
1. Davet linkleri **göreli** geliyordu (`/h#token`), WhatsApp'a hostsuz link gidiyordu → `util/Links.kt`
2. Düzenleme formları **boş açılıyordu** (`existing = null`), kaydetmek kaydı siliyordu → ekranlar kendi verisini yüklüyor

**Negatif kontrol kanıtı:** `Links.absolute`'tan origin kaldırıldığında 4 test kırıldı (run `41494665772`), geri alınınca yeşil (`41495014458`).

### Eski durum (arşiv)

| Katman | Dosya | Satır | Not |
|---|---|---|---|
| API istemcisi | `api/ApiClient.kt` | 61 | Ktor, Bearer token, üretim URL'i gömülü |
| Hata eşlemesi | `api/Errors.kt` | 50 | HTTP → `ApiException` |
| Modeller | `data/Models.kt` | 181 | `@Serializable` DTO'lar |
| Para | `data/Money.kt` | 66 | Kuruş bazlı, float yok |
| Repository | `data/Repository.kt` | 282 | 21 metot |
| Token saklama | `data/TokenStore.kt` | 68 | multiplatform-settings |
| Ekranlar | `ui/screens/` | 726 | Login, Budget, Guests, Tasks |
| Tema | `ui/theme/Theme.kt` | 48 | |
| Giriş noktaları | `androidMain`, `iosMain` | 56 | MainActivity + MainViewController |

**Toplam: 1695 satır Kotlin.**

### Çalışan kısımlar

- Android debug APK derleniyor (10.5 MB, artifact `13136878115`)
- iOS framework derleniyor (56 MB, `dugunce-ios-framework`)
- Dört ekran: giriş, bütçe, davetli, görev
- Repository'nin 21 metodu backend'in gerçek sözleşmesiyle eşleşiyor (aşağıdaki 1 hata düzeltildi)

### Kalan işler — dış bağımlılık

Aşağıdakiler **mobil kod eksikliği değil**, başka aşamalara veya platformlara bağlı:

| # | Konu | Gerçek engel |
|---|---|---|
| 1 | **iOS Xcode projesi** | Swift kaynak hazır (`iOSApp.swift`, `ContentView.swift`, `Info.plist`, `.entitlements`), ama `iosApp.xcodeproj` yalnızca macOS'ta Xcode ile üretilir. Kurulum adımları `mobile/iosApp/README.md`'de |
| 2 | **iOS push** | Android FCM uçtan uca bağlı (2026-11-05: cihaz kaydı, sessiz saat, 4 tetikleyici). iOS `PushNotifications.ios.kt` iskelet — APNs gönderimi yok |
| 3 | **Görev fotoğrafları** | Aşama 6 (R2 presigned URL + kota) yapılmadı. Spec sırası: fotoğraflar mobilde de görünmeli, ama önce Aşama 6 |
| 4 | **Satın alma (Play Billing)** | Aşama 2.5. Plan ekranı ve limit metinleri hazır, mağaza entegrasyonu yok |
| 5 | **iOS'ta rehberden davetli seçimi** | Android `ContactPicker` bağlı (`GuestScreens`); iOS `CNContactPickerViewController` bu sürümde bağlı değil. Manuel + toplu ekleme çalışıyor |
| 6 | **Offline yazma kuyruğu** | Spec §6b v1.1'e erteledi; okuma önbelleği çalışıyor |

### Düzeltilen bug (2026-11-03) — taksit takvimi boş

**Belirti:** Taksitli harcama eklendi, panel "yaklaşan ödemeler"de göründü
(özet ayrı uçtan gelir), ama taksit takvimi "taksitli bir harcama
eklediğinde aylık ödeme planı burada görünür" diyordu.

**Kök neden:** `listByWedding` yalnızca harcama kolonlarını seçiyordu —
`installments` alanı **hiç doldurulmuyordu**. İstemci
`e.installments.map { … }` üzerinde boş dizi görüyordu. Özet ucu taksitleri
doğrudan topladığı için panel çalışıyordu; iki uç farklı davranıyordu.

**Düzeltme:** `listByWedding` tüm harcamaların taksitlerini **tek sorguda**
(`inArray`) yükleyip bellekte gruplayarak ekliyor. Harcama başına ayrı sorgu
N+1 olurdu (100 harcama → 101 sorgu). `expenseId` istemciye sızdırılmıyor.

**Canlı doğrulama:**
```
harcama: Takvim Testi | taksit sayısı: 4
   1 2026-01 300000 PENDING
   2 2026-02 300000 PENDING
   3 2026-03 300000 PENDING
   4 2026-04 300000 PENDING
```

**Testler:** `installments-in-list.test.ts` (5). Negatif kontrol: blok
kaldırılınca 5 test kırılıyor.

### Düzeltilen bug (2026-11-03) — cihaz testi

Kullanıcı gerçek cihazda test etti, 3 hata bildirdi:

| # | Belirti | Kök neden | Düzeltme |
|---|---|---|---|
| 1 | Linke tıklayınca "sunucuya ulaşılamadı", internet varken | `/auth` sayfası `dugunce.com.tr`'de, API `api.dugunce.com.tr`'de — **auth uçlarında CORS yoktu**. Tarayıcı yanıtı okuyamıyor, `fetch` "Failed to fetch" atıyor | Auth route'larına `corsForInvitations` eklendi (beyaz liste, wildcard yok) |
| 2 | İlk harcama eklerken "beklenmeyen bir hata oluştu" | `Kurus = bigint`; Express `res.json()` BigInt'te **patlıyor**: `TypeError: Do not know how to serialize a BigInt`. Harcama uçlarının **hepsi** 500 dönüyordu | `app.set('json replacer')` — BigInt → string (zaten doğru tel formatı) |
| 3 | (canlı testte bulundu) Tutar 100 katı | Mobil `parseToKurus` **kuruş** döndürüyor, backend `amount` alanını **TL** bekleyip 100 ile çarpıyor | `Money.kurusToTlString()` — `"1200000"` → `"12000.00"` |

**Canlı doğrulama:**
```
CORS        : access-control-allow-origin: https://dugunce.com.tr  ✅
harcama ekle: 200, amountKurus "1200000" (12.000 TL)               ✅
```

**Testler:** `bigint-json.test.ts` (7) — BigInt serileştirme, hassasiyet,
iç içe nesne, CORS (izinli/izinsiz origin, preflight). Negatif kontrol:
replacer kaldırılınca 3 test kırılıyor.

**Yeni CI kontrolü:** `check-kotlin-imports.mjs` — eksik import sınıfı
hata 3 kez CI döngüsü kaybettirdi, artık derlemeden önce yakalanıyor.

### Düzeltilen bug (2026-11-03) — giriş akışı

Kullanıcı bildirimi: "mail giriyorum, doğrulama maili geliyor ama bağlantıya
tıklayınca onay alamıyorum; kodu gireyim deyince mail alanına dönüyor; kod
geçersiz diyor."

**4 ayrı hata, her biri bir belirtiyi üretiyordu:**

| # | Hata | Belirti | Düzeltme |
|---|---|---|---|
| 1 | Backend linki `https://dugunce.com.tr/auth#<token>` (token **fragment**'te, sunucuya gitmez). Android `getQueryParameter`, iOS `queryItems` fragment'ı **okumaz** | Bağlantıya tıklayınca onay yok | Her iki istemci fragment'ı da ayrıştırıyor (`#token` ve `#token=...`) |
| 2 | `/auth` sayfası **hiç yoktu** — SPA fallback ana sayfayı döndürüyordu | Link açılacak yer bulamıyor | `frontend/public/auth/index.html`: token'ı API'ye doğrular, başarı/hata gösterir, `dugunce://` ile uygulamayı açar, token'ı adres çubuğundan siler |
| 3 | `onEnterCode` → `resetTo(LOGIN)` ekranı **e-posta modunda** yeniden kuruyordu | "Tekrar mail alanına geçiyor" | `AppState.showCodeEntry` + `LoginScreen(startWithCode)` |
| 4 | `AuthResponse.expiresIn` zorunluydu ama backend **göndermiyor** | Doğrulama başarılı olsa bile JSON çözümleme patlar | Varsayılan `900` |

**Kanıt (canlı, gerçek token'larla):**
```
KOD ile verify  (e-posta YOK)  → 200 + accessToken + refreshToken  ✅
TOKEN ile verify (fragment)    → 200 + accessToken                 ✅
aynı token tekrar              → 401 "Geçersiz veya süresi dolmuş"  ✅
```
Test verisi silindi (2 kullanıcı, sahipsiz token yok).

**Regresyon testleri:** `tests/auth/magic-link-flow.test.ts` (12 test) —
link biçimi, fragment'ın sunucuya gitmemesi, kodun e-posta gerektirmemesi,
tek kullanımlık olması, süre ve deneme limiti.

**Güvenlik başlıkları:** `/auth` için `no-store`, `noindex`, `no-referrer`.

**5. hata (canlı testte bulundu):** Cloudflare Pages `/auth` isteğini `/auth/`
adresine **308** ile yönlendiriyordu. Tarayıcılar fragment'ı genelde taşır ama
**garanti değil** — token'ın tamamı fragment'te olduğu için bu, zincirin en
kırılgan halkasıydı. Backend artık doğrudan `/auth/` üretiyor; `_redirects`
eski linkler için güvenlik ağı.

**Canlı uçtan uca doğrulama (gerçek link, gerçek token):**
```
link  : https://dugunce.com.tr/auth/#qaRoxh…
sayfa : 200 (5990 bayt, doğru başlık)
verify: 200 + accessToken + refreshToken  ✅
```
Test verisi silindi.

### Düzeltilen bug (2026-11-02)

`deleteGuest` yanlış uç kullanıyordu:

```kotlin
// ÖNCE — hiç çalışmıyordu
api.http.patch("weddings/$weddingId/guests/$guestId") { setBody(mapOf("deleted" to true)) }

// SONRA
api.http.delete("weddings/$weddingId/guests/$guestId")
```

**Kanıt:** `validateGuestPatch` probe'u → `REDDEDİLDİ: [{"code":"custom","message":"Güncelleme boş olamaz","path":[]}]`.
`patchSchema` bilinmeyen `deleted` alanını `.strip()` ile atıyor, geriye boş nesne kalıyor ve 400 dönüyordu. Backend'de `DELETE /weddings/:id/guests/:gid` zaten vardı (204).

---

## Açık işler — öncelik sırası

| Öncelik | İş | Neden |
|---|---|---|
| ~~P0~~ | ~~Deploy otomasyonu~~ | ✅ tamamlandı (2026-11-02) |
| ~~P0~~ | ~~Mobil testler (`commonTest`)~~ | ✅ 231 test, 0 hata (2026-12-02) |
| ~~P1~~ | ~~Mobil eksik ekranlar~~ | ✅ 29 ekran bağlı (Ayarlar, harcama formu, taksit takvimi, kartlar, şablon) |
| ~~P2~~ | ~~Aşama 7 — admin paneli~~ | ✅ tamamlandı (2026-11-05) |
| **P0** | **Admin 2FA (TOTP)** | `SECURITY §1.3` zorunlu diyor; `totp_secret` / `recovery_codes` kolonları migration 0010'da var, akış yok — panel şu an yalnız parolayla açılıyor |
| **P1** | Aşama 2.5 — satın alma | Tüm limitler hazır, kapı yok; premium satılamıyor |
| **P1** | iOS: `iosApp.xcodeproj` + APNs | Swift kaynak hazır, proje dosyası macOS'ta Xcode ile üretilecek |
| **P2** | Aşama 6 — görev fotoğrafları (R2) | |
| **P3** | Aşama 8 — güvenlik denetimi | `SECURITY §8`'deki 14 testin hiçbiri işaretli değil |

---

## Güvenlik borcu

| Konu | Durum |
|---|---|
| `SECURITY §1.2 #3` (token TTL) | ✅ kapatıldı, canlıda doğrulandı |
| `SECURITY §1.3` (admin TOTP 2FA) | ⬜ sütunlar hazır, doğrulama akışı yok |
| `DELETE /notifications/device` sahiplik kontrolü | ✅ kapatıldı (2026-11-05, `82eda56`) |
| `SECURITY §1.2 #4` (kısa ömürlü oturum) | ✅ kapatıldı, canlıda doğrulandı |
| Deploy SSH anahtarı | ⚠️ `razelkull` hesabında `authorized_keys`'te — iş bitince silinmeli |
| serv00 DB + Brevo şifreleri | ⚠️ sohbette açık — rotate edilmeli |
| Sohbete yapıştırılan GitHub PAT | ⚠️ iptal edilmeli (`gh` keyring OAuth ile çalışıyor) |
| `SECURITY §8` yayın öncesi 14 test | ⬜ Aşama 8'de |

---

## Depo notları

- **Aktif dal `master`.** Uzakta duran `chore/kotlin-compose-upgrade`,
  `chore/material-symbols` ve `feat/mobil-tasarim-pilot` dalları master'ın
  atasıdır (0 commit ileri) — GitHub'da silinebilir.
- `docs/STAGE-*.md` ve bu dosyanın aşama tabloları tarihsel kayıt; güncel
  sayılar "Doğrulama" bölümündedir.
- Admin SPA derlemesi `frontend/public/spa/` altına yazılır; bu dizin
  `.gitignore`'da, CI'da üretilir.

---

## Nasıl doğrulanır

### Doğrulama (2026-12-02, temiz klonda çalıştırıldı)

| Katman | Komut | Sonuç |
|---|---|---|
| Backend test | `npm run build && npm test` | 1324 geçti, 12 atlandı; tek "başarısız" `dist/` yokluğundandı, build sonrası geçti (84 sn) |
| Backend typecheck | `npm run typecheck` | 0 hata |
| Backend build | `npm run build` | temiz, `dist/db/migrations` kopyalandı |
| Admin | `npm test` | 137 geçti / 17 dosya (10 sn) |
| Mobil | `./gradlew :composeApp:testDebugUnitTest` | 231 geçti, 0 hata (4 dk 23 sn) |
| Canlı API | `curl https://api.dugunce.com.tr/health/deep` | `{"status":"ok","db":"ok"}` |

```bash
cd backend && npm run build && npm test && npm run typecheck
cd ../admin && npm test
cd ../mobile && ./gradlew :composeApp:testDebugUnitTest   # JDK 17+ ve local.properties gerekir
```

Mobil için `mobile/local.properties` gerekir (`sdk.dir=` Android SDK yolu); dosya
`.gitignore`'da, commit edilmez — `local.properties.example`'ı kopyalayın.

---

## Geliştirici notu — CI bekleme

Push sonrası `sleep` ile beklemek yanlıştı. Ölçüm (son 5 mobil koşu):
**51, 56, 62, 115, 116 saniye** — ortalama ~80 sn. `sleep 210` her seferinde
~130 sn boşa harcıyordu, üstelik yavaş bir günde yetmeyebilirdi.

Doğru araç: `./scripts/wait-ci.sh <workflow> [sha]`
- Koşuyu **commit SHA'sına göre** bulur (`--limit 1` önceki koşuyu döndürebilir)
- `gh run watch` ile **bitene kadar** bekler, sabit süre varsaymaz
- Yol filtresi commit'i kapsamıyorsa hangi dosyaların değiştiğini söyler
- Gerçek süreyi raporlar: `✅ mobile-ci.yml başarılı (121sn)`
