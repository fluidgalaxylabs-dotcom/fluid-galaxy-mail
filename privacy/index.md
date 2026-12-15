---
title: Gizlilik Politikası / Privacy Policy
---

# Fluid Galaxy Mail: Gizlilik Politikası / Privacy Policy

Son güncelleme / Last updated: 15 December 2026

## Türkçe

Fluid Galaxy Mail ("uygulama"), Fluid Galaxy Labs tarafından geliştirilen bir Android e-posta istemcisidir. Bu politika uygulamanın hangi verileri nasıl işlediğini açıklar.

### Uygulamanın işlediği veriler

Uygulama, eklediğiniz posta hesaplarını yönetmek için şunları işler: e-posta adresiniz ve görünen adınız, sunucu ayarları, e-postalarınız (başlık, içerik, ekler), klasörleriniz ve uygulama ayarlarınız. Bu veriler **yalnızca cihazınızda**, uygulamanın özel depolama alanında saklanır; çevrimdışı okuma ve arama için önbelleğe alınır.

Giriş bilgileri (OAuth erişim/yenileme belirteçleri veya uygulama şifreleri) cihazınızda, Android Keystore'da tutulan bir anahtarla şifrelenerek saklanır.

### Posta sağlayıcılarına bağlantı

Uygulama, telefonunuzdan doğrudan posta sağlayıcınızın sunucularına (ör. Google, Microsoft, Yahoo, Apple, Yandex veya seçtiğiniz IMAP/SMTP sunucusu) şifreli bağlantı (TLS) kurar. E-postalarınızın içeriği bizim sunucularımıza gönderilmez, bizim tarafımızdan okunmaz, taranmaz veya çıkarılmaz.

OAuth ile giriş yaptığınızda yalnızca e-postalarınızı okumak, yönetmek ve göndermek için gereken izinler istenir. Bu izinleri istediğiniz zaman hesabı uygulamadan kaldırarak veya sağlayıcınızın hesap ayarlarından iptal edebilirsiniz.

### Yahoo ve AOL verileri

Yahoo/AOL hesaplarından alınan veriler yalnızca e-postalarınızı uygulamada göstermek ve sizin isteğinizle yönetmek (okundu işaretleme, taşıma, silme, gönderme vb.) için kullanılır. Bu veriler reklam, hedefleme, profil çıkarma, para kazanma veya etkileşim takibi için kullanılmaz; hiçbir üçüncü tarafla paylaşılmaz veya satılmaz.

### Anlık bildirimler (Gmail ve Outlook)

Yeni postayı hemen haber verebilmek için Cloudflare üzerinde çalışan kendi sunucumuz kullanılır. Bu sunucu e-postalarınızın içeriğini hiçbir zaman almaz, görmez ve saklamaz. Sunucuda saklanan tek şey, e-posta adresinizin tek yönlü özeti (SHA-256) ile telefonunuzun Firebase Cloud Messaging (FCM) bildirim belirtecidir.

- **Gmail:** Gmail'e "yeni posta gelince haber ver" kaydını telefonunuz kendi yaptığı için sunucu hiçbir Gmail verisine erişmez ve hiçbir Gmail API'sini çağırmaz. Hangi adrese ait olduğunuzu kanıtlamak için telefon, sunucuya Google oturum kimliğini (OpenID kimlik belirteci) gönderir. Bu belirteç posta erişimi vermez; sunucu onu Google'ın açık anahtarlarıyla doğrular ve saklamaz. Yeni posta geldiğinde Google sunucuya yalnızca adresinizi bildirir; sunucu telefonunuza içinde posta verisi olmayan bir "eşitle" sinyali gönderir ve telefon yeni postayı doğrudan Gmail'den çeker.
- **Outlook:** Telefon, kayıt sırasında kısa ömürlü bir Microsoft Graph erişim belirteci gönderir. Sunucu bunu yalnızca yeni posta aboneliğini kurmak veya yenilemek için kullanır ve saklamaz. Microsoft yeni posta olduğunda yalnızca abonelik kimliğini bildirir, posta içeriği göndermez.

Diğer sağlayıcılar bu sunucuyu kullanmaz.

### Google kullanıcı verileri

Fluid Galaxy Mail'in Google API'lerinden aldığı bilgileri kullanması ve başka bir uygulamaya aktarması, Sınırlı Kullanım (Limited Use) koşulları dahil [Google API Hizmetleri Kullanıcı Verileri Politikası](https://developers.google.com/terms/api-services-user-data-policy)'na uygundur. Gmail verileri yalnızca e-postalarınızı uygulamada göstermek ve sizin isteğinizle yönetmek için kullanılır; reklam için kullanılmaz, satılmaz, insanlar tarafından okunmaz ve yapay zekâ modellerini eğitmek için kullanılmaz.

### Gönderen logoları

Gönderen logoları açıksa, logoyu bulmak için yalnızca göndericinin alan adı (ör. `google.com`) DuckDuckGo'nun simge hizmetine (icons.duckduckgo.com) gönderilir. E-posta adresi veya içerik gönderilmez. Bu özellik ayarlardan kapatılabilir.

### Görseller ve bağlantılar

E-postalardaki uzak görseller varsayılan olarak engellenir. Görselleri yüklemeyi seçerseniz, göndericinin sunucusu IP adresiniz gibi bağlantı bilgilerini görebilir.

### Reklam ve analiz

Uygulamada reklam veya üçüncü taraf analiz/izleme SDK'sı yoktur.

### Yedekleme

Uygulama içinden oluşturduğunuz yedek dosyası şifrenizle korunur ve yalnızca sizin seçtiğiniz konuma kaydedilir.

### Verilerin silinmesi

Bir hesabı uygulamadan kaldırdığınızda o hesaba ait önbellek ve giriş bilgileri cihazdan silinir. Uygulamayı kaldırdığınızda tüm veriler silinir.

### Çocuklar

Uygulama 13 yaşından küçük çocuklara yönelik değildir.

### Değişiklikler

Bu politika güncellenirse bu sayfada yayımlanır.

### İletişim

fluidgalaxylabs@gmail.com

## English

Fluid Galaxy Mail ("the app") is an Android email client developed by Fluid Galaxy Labs. This policy explains what data the app handles and how.

### Data the app handles

To manage the mail accounts you add, the app handles your email address and display name, server settings, your messages (headers, bodies, attachments), folders and app settings. This data is stored **only on your device**, in the app's private storage, and cached for offline reading and search.

Sign-in credentials (OAuth access/refresh tokens or app passwords) are stored on your device, encrypted with a key held in the Android Keystore.

### Connections to mail providers

The app connects directly from your phone to your mail provider's servers (for example Google, Microsoft, Yahoo, Apple, Yandex or the IMAP/SMTP server you choose) over encrypted connections (TLS). The content of your email is not sent to our servers, and we do not read, scan or extract it.

When you sign in with OAuth, the app only requests the permissions needed to read, manage and send your email. You can revoke them at any time by removing the account from the app or in your provider's account settings.

### Yahoo and AOL data

Data received from Yahoo/AOL accounts is used only to show your email in the app and to manage it at your request (mark as read, move, delete, send and so on). It is not used for advertising, targeting, profiling, monetization or engagement tracking, and it is never shared with or sold to third parties.

### Push notifications (Gmail and Outlook)

To tell you about new mail right away, the app uses our own server running on Cloudflare. This server never receives, sees or stores the content of your email. The only things it stores are a one-way hash (SHA-256) of your email address and your phone's Firebase Cloud Messaging (FCM) token.

- **Gmail:** your phone registers with Gmail for new-mail notifications itself, so the server never accesses Gmail data and never calls a Gmail API. To prove which address it owns, the phone sends the server a Google sign-in ID token (OpenID). This token grants no mail access; the server verifies it with Google's public keys and does not store it. When new mail arrives, Google tells the server only your address; the server sends your phone a "sync" signal that contains no mail data, and the phone fetches the new mail directly from Gmail.
- **Outlook:** when registering, the phone sends a short-lived Microsoft Graph access token. The server uses it only to create or renew the new-mail subscription and does not store it. Microsoft notifies the server with the subscription id only, never with message content.

Other providers do not use this server.

### Google user data

Fluid Galaxy Mail's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Gmail data is used only to show your email in the app and to manage it at your request; it is not used for advertising, not sold, not read by humans, and not used to train AI models.

### Sender logos

When sender logos are on, only the sender's domain name (for example `google.com`) is sent to DuckDuckGo's icon service (icons.duckduckgo.com) to find the logo. No email address or content is sent. This can be turned off in Settings.

### Images and links

Remote images in email are blocked by default. If you choose to load them, the sender's server may see connection information such as your IP address.

### Ads and analytics

The app contains no ads and no third-party analytics or tracking SDKs.

### Backups

A backup file you create in the app is protected with your password and saved only where you choose.

### Deleting data

Removing an account from the app deletes its cached mail and credentials from the device. Uninstalling the app deletes all data.

### Children

The app is not directed at children under 13.

### Changes

Any update to this policy will be published on this page.

### Contact

fluidgalaxylabs@gmail.com
