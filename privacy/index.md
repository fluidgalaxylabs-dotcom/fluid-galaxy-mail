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

### Gmail anlık bildirimleri (isteğe bağlı)

Gmail hesaplarında anlık bildirim etkinse, uygulama Gmail'e yeni posta bildirimi için kayıt olur ve Cloudflare üzerinde çalışan kendi sunucumuza Firebase Cloud Messaging (FCM) cihaz belirtecinizi gönderir. Sunucu, e-posta adresinizi doğrulamak için Gmail erişim belirtecini bir kez kullanır ve **saklamaz**; yalnızca e-posta adresinizin tek yönlü özeti (SHA-256) ile FCM belirtecini saklar. Yeni posta geldiğinde Google'dan gelen bildirim (e-posta içeriği içermez) telefonunuza "posta kutusu değişti" sinyali olarak iletilir; telefon yeni postayı doğrudan Gmail'den çeker. Diğer sağlayıcılar bu sunucuyu kullanmaz.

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

### Gmail push notifications (optional)

When push is enabled for a Gmail account, the app registers with Gmail for new-mail notifications and sends your Firebase Cloud Messaging (FCM) device token to our own server running on Cloudflare. The server uses the Gmail access token once to confirm your email address and **does not store it**; it stores only a one-way hash (SHA-256) of your email address together with the FCM token. When new mail arrives, Google's notification (which contains no message content) is forwarded to your phone as a "mailbox changed" signal, and the phone then fetches the new mail directly from Gmail. Other providers do not use this server.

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
