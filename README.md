# BedenLab

Moda e-ticareti için çok kiracılı beden öneri platformu. Mağazanın beden tablosunu istatistiksel bir vücut modeliyle birleştirir ve müşteriye uygun bedeni ürün sayfasında önerir.

**Rolüm:** Ürün tasarımı, yazılım geliştirme ve üretim altyapısı, tek geliştirici<br>**Durum:** [ikas App Store](https://apps.ikas.com/tr/uygulama/3e26bf01-7f89-4eca-b128-4c73cb9d5d74)'da abonelik modeliyle yayında, [bedenlab.com](https://bedenlab.com)

<p><picture>
  <source media="(max-width: 600px)" srcset="gorsel/bedenlab-tel.png">
  <img src="gorsel/bedenlab.png" width="100%" alt="BedenLab ekranları: mağazanın beden tablosu ve beden haritası, müşterinin boy, kilo ve vücut bilgileri, ürün sayfasındaki beden önerisi.">
</picture></p>

## Problem

Beden tabloları marka, kalıp ve kumaşa göre değişir; müşteri ise vücut ölçülerini nadiren bilir. Önerinin sınırlı müşteri bilgisiyle ve tutarsız mağaza tablolarında da güvenilir kalması gerekir.

## Nasıl Çözdüm

### Öneri motoru

Boy, kilo ve vücut tipinden ölçü dağılımını tahmin eden parametrik bir model tasarladım. Motor, mağazanın tablosundaki kalıp ve esneklik payını yorumlar, mağazaya göre kalibre edilir ve e-ticaret platformundan bağımsız çalışır. Tutarsız tabloda yanlış sonuç üretmek yerine öneriyi kapatır.

### Çok kiracılı veri mimarisi

Mağaza verileri üç katmanda yalıtılır: uygulama sorguları, bileşik yabancı anahtarlar ve PostgreSQL Row-Level Security. Kiracı kimliği veritabanı işlemine bağlanır; uygulamada bir filtre unutulsa bile başka mağazanın verisi dönmez.

### Lisans ve entegrasyon

Abonelik durumu doğrulanamadığında erişim kapalı kalır. Webhook isteklerinde imza, zaman ve tekrar kontrolü yapılır. Platform erişim anahtarları AES-256-GCM ile şifreli saklanır.

### Üretim altyapısı

Uygulama, Linux sunucuda Docker ile çalışır. Yedekler düzenli alınır ve geri yükleme provasıyla sınanır. Her sürümden önce testler, tip denetimi ve bağımlılık kontrolü çalışır.

## Teknolojiler

`TypeScript` `Next.js` `React` `PostgreSQL` `Prisma` `GraphQL` `Docker`

<sub>Bu depo tanıtım amaçlıdır, kaynak kodu gizlidir.</sub>
