---
title: Gizlilik Politikası / Privacy Policy
---

# Fluid Galaxy Mail: Gizlilik Politikası / Privacy Policy

Son güncelleme / Last updated: 28 December 2026

## Türkçe

Fluid Galaxy Mail ("uygulama"), Fluid Galaxy Labs tarafından geliştirilen bir Android e-posta istemcisidir. Bu politika uygulamanın hangi verileri nasıl işlediğini açıklar.

### Uygulamanın işlediği veriler

Uygulama, eklediğiniz posta hesaplarını yönetmek için şunları işler: e-posta adresiniz ve görünen adınız, sunucu ayarları, e-postalarınız (başlık, içerik, ekler), klasörleriniz ve uygulama ayarlarınız. Bu veriler yalnızca cihazınızda, uygulamanın özel depolama alanında saklanır; çevrimdışı okuma ve arama için önbelleğe alınır.

Giriş bilgileri (OAuth erişim/yenileme belirteçleri veya uygulama şifreleri) cihazınızda, Android Keystore'da tutulan bir anahtarla şifrelenerek saklanır ve bizim sunucularımıza hiçbir zaman gönderilmez.

### Posta sağlayıcılarına bağlantı

Uygulama, telefonunuzdan doğrudan posta sağlayıcınızın sunucularına (ör. Google, Microsoft, Yahoo, Apple, Yandex veya seçtiğiniz IMAP/POP3/SMTP sunucusu) şifreli bağlantı (TLS) kurar. E-postalarınızın içeriği bizim sunucularımıza gönderilmez, bizim tarafımızdan okunmaz, taranmaz veya çıkarılmaz.

OAuth ile giriş yaptığınızda yalnızca e-postalarınızı okumak, yönetmek ve göndermek için gereken izinler istenir. Bu izinleri istediğiniz zaman hesabı uygulamadan kaldırarak veya sağlayıcınızın hesap ayarlarından iptal edebilirsiniz.

### Harcamalar ve garanti belgeleri

Uygulama, e-postalarınızdaki sipariş, fatura, abonelik ve garanti bilgilerini bulup Harcamalar ve Garanti bölümlerinde listeler. Bu tarama, IMAP ile bağlanan bir hesap eklendiğinde kendiliğinden başlar (POP3 hesapları taranmaz) ve yalnızca cihazınızda, sabit kurallarla yapılır; yapay zekâ kullanılmaz. Bulunan harcama ve garanti kayıtları yalnızca cihazınızda saklanır ve hiçbir sunucuya gönderilmez.

Yabancı para cinsinden bir harcamayı liraya çevirmek için uygulama, Türkiye Cumhuriyet Merkez Bankası'nın (www.tcmb.gov.tr) herkese açık günlük kur dosyasını indirir. Bu istekte yalnızca tarih yer alır; harcamanız, tutarınız veya hesabınız hakkında hiçbir bilgi gönderilmez. TCMB, her web sitesi gibi, telefonunuzun IP adresini görür.

Bankanızın gönderdiği kart ekstresi postalarından banka ve kart adı, kartın son dört hanesi, dönem borcu, asgari tutar, son ödeme tarihi ve kalan taksit bilgisi de okunur. Bu bilgiler yalnızca cihazınızda saklanır. Yaklaşan ödemeler ve aşılan bütçe limitleri için hatırlatma bildirimleri cihazınızda oluşturulur; bildirimde tutar yazmaz.

### Kişiler (isteğe bağlı)

İzin verirseniz uygulama, alıcı alanına yazarken ad ve e-posta adresi önermek için telefonunuzdaki kişileri okur. Kişiler yalnızca cihazınızda kullanılır ve hiçbir sunucuya gönderilmez. Seçtiğiniz alıcının adresi, postayı göndermek için posta sağlayıcınıza iletilir. İzni telefonun ayarlarından istediğiniz zaman kaldırabilirsiniz; uygulamanın geri kalanı çalışmaya devam eder.

### Yahoo ve AOL verileri

Yahoo/AOL hesaplarından alınan veriler yalnızca e-postalarınızı uygulamada göstermek, sizin isteğinizle yönetmek (okundu işaretleme, taşıma, silme, gönderme vb.) ve cihazınızda harcama ile garanti kayıtlarınızı listelemek için kullanılır. Bu veriler reklam, hedefleme, profil çıkarma, para kazanma veya etkileşim takibi için kullanılmaz; hiçbir üçüncü tarafla paylaşılmaz veya satılmaz.

### Anlık bildirimler (Gmail ve Outlook)

Yeni postayı hemen haber verebilmek için Cloudflare üzerinde çalışan kendi sunucumuz kullanılır. Bu sunucu e-postalarınızın içeriğini hiçbir zaman almaz, görmez ve saklamaz; posta kutunuza erişim veren hiçbir belirteci almaz ve posta sağlayıcınıza hiçbir istekte bulunmaz. Görevi, sağlayıcınız "bu kutuda değişiklik var" dediğinde telefonunuza, Firebase Cloud Messaging (FCM, Google) üzerinden, içinde posta verisi olmayan bir "eşitle" sinyali göndermektir. Yeni postayı telefonunuz doğrudan sağlayıcınızdan çeker.

**Gmail:** "Yeni posta gelince haber ver" kaydını telefonunuz Gmail'de kendisi yapar. Hangi adrese ait olduğunu kanıtlamak için telefon, sunucuya Google oturum kimliğini (OpenID kimlik belirteci) gönderir. Bu belirteç posta erişimi vermez; sunucu onu Google'ın açık anahtarlarıyla doğrular ve saklamaz. Yeni posta geldiğinde Google (Cloud Pub/Sub aracılığıyla) sunucuya adresinizi ve bir değişiklik numarasını bildirir; sunucu bunları saklamaz. Sunucuda saklananlar: e-posta adresinizin gizli bir sunucu anahtarıyla üretilmiş tek yönlü özeti (HMAC-SHA256) ve telefonunuzun FCM bildirim belirteci.

**Outlook:** "Yeni posta gelince haber ver" aboneliğini telefonunuz Microsoft'ta kendisi kurar ve yeniler. Telefon sunucuya yalnızca bu aboneliğin kimliğini, kendi ürettiği rastgele bir doğrulama değerini ve FCM bildirim belirtecini gönderir. Microsoft yeni posta olduğunda sunucuya abonelik kimliğini ve postanın kimlik numarasını bildirir, posta içeriği göndermez; sunucu bunları saklamaz. Sunucuda saklananlar: abonelik kimliği, doğrulama değerinin tek yönlü özeti ve telefonunuzun FCM bildirim belirteci. E-posta adresiniz Outlook için sunucuda hiçbir biçimde tutulmaz.

Bu kayıtlar, hesabı uygulamadan kaldırdığınızda silinir. Telefonunuz kaydı yenilemeyi bırakırsa kayıt kendiliğinden silinir (Outlook için en geç 4 gün, Gmail için en geç 30 gün içinde). Diğer sağlayıcılar bu sunucuyu kullanmaz.

### Google kullanıcı verileri

Fluid Galaxy Mail'in Google API'lerinden aldığı bilgileri kullanması ve başka bir uygulamaya aktarması, Sınırlı Kullanım (Limited Use) koşulları dahil [Google API Hizmetleri Kullanıcı Verileri Politikası](https://developers.google.com/terms/api-services-user-data-policy)'na uygundur. Gmail verileri yalnızca e-postalarınızı uygulamada göstermek, sizin isteğinizle yönetmek ve cihazınızda harcama ile garanti kayıtlarınızı listelemek için kullanılır; reklam için kullanılmaz, satılmaz, insanlar tarafından okunmaz ve yapay zekâ modellerini eğitmek için kullanılmaz.

### Gönderen ve firma logoları

Gönderen logoları açıksa (varsayılan olarak açıktır), logoyu bulmak için yalnızca göndericinin alan adı (ör. google.com) kullanılır. Harcamalar bölümünde de bir harcamanın firmasının logosunu göstermek için aynı şekilde yalnızca firmanın alan adı kullanılır; harcamanın tutarı, tarihi veya içeriği gönderilmez. Alan adı sırayla Google DNS'e (dns.google), logosunu yayımlayan şirketin kendi sunucusuna, DuckDuckGo'nun (icons.duckduckgo.com) ve Google'ın (www.google.com/s2/favicons) simge hizmetlerine sorulur. Bu sunucular telefonunuzun IP adresini görür. E-posta adresiniz, göndericinin tam adresi veya posta içeriği gönderilmez. Sonuç cihazınızda saklanır ve aynı alan adı yeniden sorulmaz; logosu bulunamayan bir alan adı en erken 7 gün sonra yeniden sorulur. Spam klasöründeki postalar için logo sorulmaz. Bu özellik ayarlardan kapatılabilir.

### Çeviri (Google ML Kit)

E-postaların dilini algılamak ve çevirmek için Google ML Kit kullanılır. Algılama ve çeviri telefonunuzda yapılır; e-posta metni ve çevirisi Google'a gönderilmez. Dil modelleri gerektiğinde Google'dan indirilir.

ML Kit, tanılama ve kullanım analizi için Google'a bazı teknik bilgiler gönderir: cihaz bilgisi (üretici, model, Android sürümü), uygulamanın adı ve sürümü, kurulum veya cihaz kimlikleri, algılanan dil, seçilen çeviri dilleri, metnin boyutu, performans ölçümleri ve hata kodları. Bu bilgiler şifreli bağlantıyla (HTTPS) gönderilir. Ayrıntılar: [ML Kit veri açıklaması](https://developers.google.com/ml-kit/android-data-disclosure).

### Görseller ve bağlantılar

E-postalardaki uzak görseller varsayılan olarak engellenir. Görselleri yüklemeyi seçerseniz, göndericinin sunucusu IP adresiniz gibi bağlantı bilgilerini görebilir.

### Reklam ve analiz

Uygulamada reklam veya reklam amaçlı izleme yoktur ve biz kullanımınızı analiz etmeyiz. Tek istisna, Google ML Kit'in yukarıdaki "Çeviri" bölümünde açıklanan teknik tanılama ve kullanım bilgileridir.

### Yedekleme

Uygulama içinden oluşturduğunuz yedek dosyası şifrenizle korunur ve yalnızca sizin seçtiğiniz konuma kaydedilir.

### Verilerin silinmesi {#verilerin-silinmesi}

E-postalarınız yalnızca kendi posta sağlayıcınızın sunucusunda ve cihazınızda durur; bizim sunucumuzda tutulmaz. Bizim sunucumuzda yalnızca yukarıda açıklanan anlık bildirim kaydı bulunur. Bir hesabı uygulamadan kaldırmak, posta sağlayıcınızdaki e-postalarınızı silmez; onları uygulamadan veya sağlayıcınızın kendi hizmetinden silebilirsiniz.

Bir hesabı uygulamadan kaldırdığınızda o hesaba ait önbellek ve giriş bilgileri cihazdan, anlık bildirim kaydı da sunucumuzdan silinir. Uygulamayı kaldırdığınızda cihazdaki tüm veriler silinir; sunucudaki anlık bildirim kaydı yukarıda belirtilen süre içinde kendiliğinden silinir.

Gmail hesabınıza ait anlık bildirim kaydının sunucumuzdan hemen silinmesini isterseniz, uygulamayı kullanmadan da, ilgili Gmail adresinden fluidgalaxylabs@gmail.com adresine yazmanız yeterlidir. Outlook hesapları için sunucumuzda e-posta adresinizle eşleştirilebilecek bir kayıt bulunmadığından bu yolla arama yapılamaz; Outlook kaydı, hesabı uygulamadan kaldırdığınızda hemen, uygulamayı kaldırdığınızda ise en geç 4 gün içinde kendiliğinden silinir. Sunucumuzda bunlardan başka size ait bir veri tutulmaz.

### Çocuklar

Uygulama 13 yaşından küçük çocuklara yönelik değildir.

### Değişiklikler

Bu politika güncellenirse bu sayfada yayımlanır.

### İletişim

fluidgalaxylabs@gmail.com

## English

Fluid Galaxy Mail ("the app") is an Android email client developed by Fluid Galaxy Labs. This policy explains what data the app handles and how.

### Data the app handles

To manage the mail accounts you add, the app handles your email address and display name, server settings, your messages (headers, bodies, attachments), folders and app settings. This data is stored only on your device, in the app's private storage, and cached for offline reading and search.

Sign-in credentials (OAuth access/refresh tokens or app passwords) are stored on your device, encrypted with a key held in the Android Keystore, and are never sent to our servers.

### Connections to mail providers

The app connects directly from your phone to your mail provider's servers (for example Google, Microsoft, Yahoo, Apple, Yandex or the IMAP/POP3/SMTP server you choose) over encrypted connections (TLS). The content of your email is not sent to our servers, and we do not read, scan or extract it.

When you sign in with OAuth, the app only requests the permissions needed to read, manage and send your email. You can revoke them at any time by removing the account from the app or in your provider's account settings.

### Spending and warranty records

The app finds orders, invoices, subscriptions and warranty details in your email and lists them in its Spending and Warranty sections. This scan starts by itself once an account that connects over IMAP is added (POP3 accounts are not scanned) and runs only on your device, with fixed rules; no AI is used. The spending and warranty records it finds are stored only on your device and are not sent to any server.

To convert a purchase in a foreign currency to Turkish lira, the app downloads the public daily exchange-rate file of the Central Bank of the Republic of Türkiye (www.tcmb.gov.tr). The request contains only the date; nothing about your purchase, amount or account is sent. Like any website, the bank's server sees your phone's IP address.

From card statement emails sent by your bank, the app also reads the bank and card name, the card's last four digits, the statement balance, minimum payment, due date and remaining installments. This information is stored only on your device. Reminders about upcoming payments and exceeded budget limits are created on your device and never show an amount.

### Contacts (optional)

If you allow it, the app reads the contacts on your phone to suggest names and email addresses while you type a recipient. Contacts are used only on your device and are not sent to any server. The address of the recipient you choose is passed to your mail provider in order to send the message. You can withdraw the permission at any time in your phone's settings; the rest of the app keeps working.

### Yahoo and AOL data

Data received from Yahoo/AOL accounts is used only to show your email in the app, to manage it at your request (mark as read, move, delete, send and so on) and to list your spending and warranty records on your device. It is not used for advertising, targeting, profiling, monetization or engagement tracking, and it is never shared with or sold to third parties.

### Push notifications (Gmail and Outlook)

To tell you about new mail right away, the app uses our own server running on Cloudflare. This server never receives, sees or stores the content of your email; it never receives any token that gives access to your mailbox, and it makes no request to your mail provider. Its job is, when your provider says "this mailbox changed", to send your phone a "sync" signal that contains no mail data, through Firebase Cloud Messaging (FCM, Google). Your phone then fetches the new mail directly from your provider.

**Gmail:** your phone registers with Gmail for new-mail notifications itself. To prove which address it owns, the phone sends the server a Google sign-in ID token (OpenID). This token grants no mail access; the server verifies it with Google's public keys and does not store it. When new mail arrives, Google (through Cloud Pub/Sub) tells the server your address and a change number; the server does not store them. What the server stores: a one-way keyed hash (HMAC-SHA256, made with a secret server key) of your email address, and your phone's FCM token.

**Outlook:** your phone creates and renews the new-mail subscription at Microsoft itself. The phone sends the server only the id of that subscription, a random verification value it generated, and its FCM token. When new mail arrives, Microsoft tells the server the subscription id and the id number of the message, never its content; the server does not store them. What the server stores: the subscription id, a one-way hash of the verification value, and your phone's FCM token. For Outlook, your email address is not kept on the server in any form.

These records are deleted when you remove the account from the app. If your phone stops renewing a record, it is deleted automatically (within 4 days for Outlook, within 30 days for Gmail). Other providers do not use this server.

### Google user data

Fluid Galaxy Mail's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Gmail data is used only to show your email in the app, to manage it at your request and to list your spending and warranty records on your device; it is not used for advertising, not sold, not read by humans, and not used to train AI models.

### Sender and company logos

When sender logos are on (they are on by default), only the sender's domain name (for example google.com) is used to find the logo. In the Spending section, the logo of a purchase's company is found in the same way, using only the company's domain name; the amount, date or content of the purchase is not sent. The domain is looked up, in this order, at Google DNS (dns.google), at the company's own server when it publishes a logo, and at the icon services of DuckDuckGo (icons.duckduckgo.com) and Google (www.google.com/s2/favicons). These servers see your phone's IP address. Your email address, the sender's full address and the content of the mail are not sent. The result is kept on your device and the same domain is not looked up again; a domain for which no logo was found is asked about again after 7 days at the earliest. No logo is looked up for mail in the Spam folder. This can be turned off in Settings.

### Translation (Google ML Kit)

The app uses Google ML Kit to detect the language of email and to translate it. Detection and translation run on your phone; the text of your email and its translation are not sent to Google. Language models are downloaded from Google when needed.

For diagnostics and usage analytics, ML Kit sends Google some technical information: device information (manufacturer, model, Android version), the app's name and version, installation or device identifiers, the detected language, the chosen translation languages, the size of the text, performance measurements and error codes. This information is sent over an encrypted connection (HTTPS). Details: [ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure).

### Images and links

Remote images in email are blocked by default. If you choose to load them, the sender's server may see connection information such as your IP address.

### Ads and analytics

The app contains no ads and no advertising tracking, and we do not analyze how you use it. The only exception is the technical diagnostics and usage information sent by Google ML Kit, described under "Translation" above.

### Backups

A backup file you create in the app is protected with your password and saved only where you choose.

### Deleting data {#deleting-data}

Your email is kept only on your own mail provider's server and on your device; it is not kept on our server. Our server holds only the push notification record described above. Removing an account from the app does not delete the email held by your mail provider; you can delete that email in the app or in your provider's own service.

Removing an account from the app deletes its cached mail and credentials from the device, and its push notification record from our server. Uninstalling the app deletes all data on the device; the push notification record on the server is deleted automatically within the period given above.

If you want the push notification record of your Gmail account deleted from our server right away, you can ask for it without using the app by writing to fluidgalaxylabs@gmail.com from the Gmail address concerned. For Outlook accounts our server holds nothing that can be matched to your email address, so a record cannot be looked up this way; an Outlook record is deleted at once when you remove the account from the app, and automatically within 4 days at the latest after you uninstall the app. We hold no other data about you on our servers.

### Children

The app is not directed at children under 13.

### Changes

Any update to this policy will be published on this page.

### Contact

fluidgalaxylabs@gmail.com
