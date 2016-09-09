# Ön Otorizasyon İşlemi

Ön otorizasyon işlemi _(PreAuth)_ ödeme tutarını bloke eder. Ödemeyi mağazanıza almanız için ön otorizasyonu kapatmanız _(Capture)_ gerekir. 10 gün içinde ön otorizasyonu kapatmazsanız bloke kalkar. Bloke edilen tutarı kart sahibi bloke kalkana kadar ya da otorizasyon kapanana kadar kullanamaz.

Ön otorizasyonu açmak için **authorize** metodunu kullanın. Kredi kartı bilgileri, mağaza numarası, 3d güvenlik şifresi gibi verileri tanımladıktan sonra authorize metodunu çalıştırıp yönlendirmesini sağlayın. Yönlendirme (form-post) işlemini _$response->redirect()_ metodu ile yapabilirsiniz. _returnUrl_ ya da _failUrl_ sayfasına yanıtı döner. Yanıtı okumak için **completeAuthorize** metodunu kullanın. _$response->isSuccessful()_ metodu işlemin başarılı olup olmadığını kontrol eder.
_$response->getMessage()_ metodu ile eğer hata varsa mesajı okuyabilirsiniz.

Ön otorizasyonu kapatmak (satışa çevirmek) için **capture** metodunu kullanın. Otorizasyonu kapatmak için sadece sipariş numarasını _(orderId)_ yollamanız yeterli.

## Ön otorizasyon isteği (authorize)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('test');
$gateway->setClientId('700655000200');
$gateway->setStoreKey('TRPS1234');
$gateway->setFirmName('Test Firması');

$card = [
    'number'        => '4508034508034509',
    'expiryMonth'   => '12',
    'expiryYear'    => '16',
    'cvv'           => '000',
    'email'         => 'card@card.com',
    'firstname'     => 'Test',
    'lastname'      => 'Card',
];

try {

    $options = [
        'amount'        => 19.80,
        'currency'      => 949, //TRY
        'installment'   => 1,
        'orderid'       => 'S-1234567',
        'returnUrl'     => 'http://localhost:8000/return.php',
        'cancelUrl'     => 'http://localhost:8000/return.php',
        'card'          => $card,
    ];

    // Auth (Satış)
    $response = $gateway->authorize($options)->send();

    if ($response->isRedirect()) {
        // doğrulama için sağlayıcının 3d kapısına yönlendiriyor
        $response->redirect();
    } else {
        // işlem gerçekleşmedi
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}
```

## Ön otorizasyon isteğinin yanıtı (completeAuthorize)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('test');
$gateway->setClientId('700655000200');
$gateway->setStoreKey('TRPS1234');
$gateway->setUsername('mavican');
$gateway->setPassword('ISBANK071');

try {

    // Complete (Ön otorizasyon sonucu)
    $response = $gateway->completeAuthorize()->send();
    
    if ($response->isSuccessful()) {
        // ön otorizasyon yapıldı
    } else {
        // hata oluştu
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}

```

## Ön otorizasyonu kapatma (capture)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('test');
$gateway->setClientId('700655000200');
$gateway->setStoreKey('TRPS1234');
$gateway->setUsername('mavican');
$gateway->setPassword('ISBANK071');

try {

    // Capture (Ön otorizasyonu kapatma)
    $options = ['orderid' => 'S-1234567'];
    $response = $gateway->capture($options)->send();

    if ($response->isSuccessful()) {
        // satış başarılı
    } else {
        // hata oluştu, ön otorizasyon hala açık
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}

```