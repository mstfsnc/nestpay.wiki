# Satış İşlemi

Satış işlemi _(Auth)_ ödemeyi doğrudan mağazanıza geçirir. Ön otorizasyondan farklı olarak satışı tamamlamak için tekrardan bir istek yollamazsınız.

Satış için **purchase** metodunu kullanın. Kredi kartı bilgileri, mağaza numarası, 3d güvenlik şifresi gibi verileri tanımladıktan sonra purchase metodunu çalıştırıp yönlendirmesini sağlayın. Yönlendirme (form-post) işlemini _$response->redirect()_ metodu ile yapabilirsiniz. _returnUrl_ ya da _failUrl_ sayfasına yanıtı döner. Yanıtı okumak için **completePurchase** metodunu kullanın. _$response->isSuccessful()_ metodu işlemin başarılı olup olmadığını kontrol eder.
_$response->getMessage()_ metodu ile eğer hata varsa mesajı okuyabilirsiniz.

## Satış isteği (purchase)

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
    $response = $gateway->purchase($options)->send();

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

## Satış isteğinin yanıtı (completePurchase)

```php

use Omnipay\Omnipay;

$gateway = Omnipay::create('Nestpay');
$gateway->setBank('test');
$gateway->setClientId('700655000200');
$gateway->setStoreKey('TRPS1234');
$gateway->setUsername('mavican');
$gateway->setPassword('ISBANK071');

try {

    // Complete (Satış sonucu)
    $response = $gateway->completePurchase()->send();
    
    if ($response->isSuccessful()) {
        // satış gerçekleşti
    } else {
        // işlem gerçkelşemedi
        echo $response->getMessage();
    }

} catch (\Exception $e) {
    echo $e->getMessage();
}

```