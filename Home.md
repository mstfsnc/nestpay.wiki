## Kurulum

	composer require mstfsnc/nestpay

ya da

```json
{
    "require": {
        "mstfsnc/nestpay": "~1.0.0"
    }
}
```

## Kullanım
Wiki sayfalarında [nestpay işbankası](https://entegrasyon.asseco-see.com.tr/isbank/report/user.login)ndan oluşturduğum kullanıcı bilgilerini yazdım. Kart bilgileri de dökümanda verilen test kartları. _setBank()_ metodunu İş Bankası için **isbank**, Akbank için **akbank**, Finansbank için **finansbank**, Halk Bankası için **halkbank**, Anadolubank için **anadolubank** olarak tanımlayın. Eğer test ortamındaysanız _setBank()_ metodunu **test** olarak tanımlayın. Bankanızın sizinle paylaştığı dökümanlarda clientId, storeKey, username, password gibi verileri ilgili metodlar aracılığı ile tanımlayın.

```php
use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('#BankName'); // test ortamı için 'test'
$gateway->setClientId('#ClientId');
$gateway->setStoreKey('#StoreKey');
$gateway->setFirmName('#FirmName');
```
Artık gateway değişkenindeki örnek ile işlem yapabilirsiniz. Örnek kodları aşağıda sıraladım. **Eğer test ortamında (_setBank('test')_) wiki sayfalarındaki kullanıcı bilgileriyle hata alıyorsanız şifresi değişmiş olabilir. Test ortamındaki api kullanıcısı oluşturma gibi sayfalar herkese açık. Bu sayfalardan (örnek olarak [iş bankası için](https://entegrasyon.asseco-see.com.tr/isbank/report/user.login)) kendinize yeni bir kullanıcı oluşturmanızı öneririm.**

 * [Satış](https://github.com/mstfsnc/nestpay/wiki/Sat%C4%B1%C5%9F-%C4%B0%C5%9Flemi)
 * [Ön otorizasyon](https://github.com/mstfsnc/nestpay/wiki/%C3%96n-Otorizasyon-%C4%B0%C5%9Flemi)
 * [İptal](https://github.com/mstfsnc/nestpay/wiki/%C4%B0ptal)
 * [İade](https://github.com/mstfsnc/nestpay/wiki/%C4%B0ade)