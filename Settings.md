[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Settings

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|expireAt|_string_|$settings->setExpireAt($expireAt)|
|**maxInstallments**|_string_|$settings->setMaxInstallments($maxInstallments)|
|attempts|_string_|$settings->setAttempts($attempts)|
|shoppingCartRecovery|_[ShoppingCartRecovery](https://github.com/Marjoel/redepay-sdk-php/wiki/ShoppingCartRecovery)_|$settings->setShoppingCartRecovery($shoppingCartRecovery)|

```php
$shoppingCartRecovery = new \RedePay\ShoppingCartRecovery\ShoppingCartRecovery();
$shoppingCartRecovery->setEnable(true);
$shoppingCartRecovery->setFirstAlert(12); // horas
$shoppingCartRecovery->setSecondAlert(24); // horas
$shoppingCartRecovery->setThirdAlert(48); // horas
$shoppingCartRecovery->setFourthAlert(72); // horas
$shoppingCartRecovery->setLogoUrl("https://www.minhaloja.com.br/logo");

$settings = new \RedePay\Settings\Settings();
$settings->setExpiresAt("2017-02-01T15:00:00+02:00");
$settings->setMaxInstallments(3);
$settings->setAttempts(1);
$settings->setShoppingCartRecovery($shoppingCartRecovery);
```