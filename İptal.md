# İptal

İptal işlemi _(Void)_ gerçekleşen bir satışı gün sonu gelmeden tutarın tamamını karta geri gönderir. Satış işleminden sonraki günlerde iptal isteği başarısız döner.

İptal için **void** metodunu kullanın, parametre olarak sadece sipariş numarasını (orderId) yollamanız yeterli.

## İptal isteği (void)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('test');
$gateway->setClientId('700655000200');
$gateway->setStoreKey('TRPS1234');
$gateway->setUsername('mavican');
$gateway->setPassword('ISBANK071');

try {

    // Void (iptal)
    $options = ['orderid' => 'S-1234567'];
    $response = $gateway->void($options)->send();

    if ($response->isSuccessful()) {
        // iptal edildi
    } else {
        // hata oluştu
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}

```