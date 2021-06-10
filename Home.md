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

$gateway->setUsername('#Username'); // Canlı ortamda kullanılacaktır. Banka tarafından verilen pos kullanıcı adı.
$gateway->setPassword('#Password'); // Canlı ortamda kullanılacaktır. Banka tarafından verilen pos şifresi.

$gateway->setBillName('#BillName'); // Opsiyonel, banka panelinde fatura adında gözükecek
$gateway->setDeliveryName('#Delivery'); // Opsiyonel, banka panelinde teslimat adında gözükecek

```
Aşağıda örnek senaryolar üzerinden satış vs gibi bir işlemi nasıl başlayıp nasıl kapatacağınızın örnek kodlarını paylaştım. Bu sayfalardaki örnek kodları kullanabilirsiniz. İlgili örnek kodlarda # ile başlayan değerleri doldurup test edebilirsiniz.

 * [Satış](https://github.com/mstfsnc/nestpay/wiki/Sat%C4%B1%C5%9F-%C4%B0%C5%9Flemi)
 * [Ön otorizasyon](https://github.com/mstfsnc/nestpay/wiki/%C3%96n-Otorizasyon-%C4%B0%C5%9Flemi)
 * [İptal](https://github.com/mstfsnc/nestpay/wiki/%C4%B0ptal)
 * [İade](https://github.com/mstfsnc/nestpay/wiki/%C4%B0ade)