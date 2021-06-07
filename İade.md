İade işlemi _(Refund)_ **gerçekleşen bir satışın daha sonraki bir gün, tutarın belirli bir kısmını veya tamamını** karta geri gönderir. İade işlemi, iptal işlemi gibi ödeme tutarını karta hemen yansıtmayabilir. Bu konuda çok bilgim yok, sanırım kazanılan puanların iadesi, merkez bankası prosedürleri vs. gibi sebeplerden dolayı karta yansıması gecikebilir.

İade için **refund** metodunu kullanın, parametre olarak sadece sipariş numarasını (orderId) yollamanız yeterli.

## İade isteği (refund)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('#BankName'); // test ortamı için 'test'
$gateway->setClientId('#ClientId');
$gateway->setStoreKey('#StoreKey');
$gateway->setUsername('#ApiUserUsername');
$gateway->setPassword('#ApiUserPassword');

try {

    // Refund (İade)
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