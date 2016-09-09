# İade

İade işlemi _(Refund)_ gerçekleşen bir satışı aynı gün ya da daha sonra tutarın belirli bir kısmını veya tamamını karta geri gönderir. İade işlemi, iptal işlemi gibi ödeme tutarını karta hemen yansıtmayabilir. Bu konuda çok bilgim yok, sanırım kazanılan puanların iadesi, merkez bankası prosedürleri vs. gibi sebeplerden dolayı karta yansıması gecikebilir.

İade için **refund** metodunu kullanın, parametre olarak sadece sipariş numarasını (orderId) yollamanız yeterli.

## İade isteği (refund)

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
    $response = $gateway->refund($options)->send();

    if ($response->isSuccessful()) {
        // iade edildi
    } else {
        // hata oluştu
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}

```