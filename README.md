# BedenLab

Moda e-ticareti için geliştirdiğim çok kiracılı (multi-tenant) beden öneri platformu. Mağazanın beden tablosunu istatistiksel bir vücut modeliyle birleştirir ve müşteriye doğru bedeni doğrudan ürün sayfasında önerir.

**Rol:** Tek geliştirici; ürün tasarımı, mimari, geliştirme ve canlı ortam yönetimi<br>**Durum:** [ikas App Store](https://apps.ikas.com/tr/uygulama/3e26bf01-7f89-4eca-b128-4c73cb9d5d74)'da abonelik modeliyle canlıda, [bedenlab.com](https://bedenlab.com)

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/bedenlab-tel.png">
  <img src="gorsel/bedenlab.png" width="100%" alt="BedenLab ekranları: mağazanın beden tablosu ve beden haritası, müşterinin boy, kilo ve vücut bilgileri, ürün sayfasındaki beden önerisi.">
</picture></p>

## Teknik Zorluk

Beden tabloları marka, kalıp ve kumaşa göre değişir; müşteri ise ölçülerini çoğu zaman bilmez. Önerinin sınırlı veriyle ve tutarsız tablolarda bile güvenilir kalması gerekir.

## Mimari ve Çözümler

### Öneri Motoru

Boy, kilo ve vücut tipinden ölçü dağılımını tahmin eden parametrik bir model tasarladım. Motor, mağazanın kalıp ve esneklik payını yorumlar, mağaza bazında kalibre edilir ve e-ticaret platformundan bağımsız çalışır. Güvenilir sonuç üretemeyeceği tablolarda yanlış öneri vermek yerine kendini kapatır.

### Çok Kiracılı Veri İzolasyonu

Mağaza verileri üç katmanda yalıtılır: uygulama sorguları, bileşik yabancı anahtarlar ve PostgreSQL Row-Level Security. Kiracı kimliği veritabanı işlemine bağlanır; uygulamada bir filtre unutulsa bile başka mağazanın verisi dönmez.

### Lisans ve Entegrasyon Güvenliği

Abonelik doğrulanamadığında erişim kapalı kalır. Webhook isteklerinde imza, zaman damgası ve tekrar kontrolü yapılır; platform erişim anahtarları AES-256-GCM ile şifreli saklanır.

### Canlı Ortam ve Sürüm Süreci

Uygulama Linux sunucuda Docker ile çalışır. Yedekler düzenli alınır ve geri yükleme provalarıyla doğrulanır. Her sürüm testlerden, tip denetiminden ve bağımlılık kontrolünden geçmeden yayına çıkmaz.

## Teknoloji Yığını

`TypeScript` `Next.js` `React` `PostgreSQL` `Prisma` `GraphQL` `Docker`

<sub>Bu depo ürünün tanıtım sayfasıdır; kaynak kodu gizlidir.</sub>
