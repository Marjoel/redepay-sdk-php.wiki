[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Settings

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|expireAt|_string_|$settings->setExpireAt("data de expiração")|
|**maxInstallments**|_string_|$settings->setMaxInstallments("máximo de parcelas")|
|attempts|_string_|$settings->setAttempts("número de tentativas")|
|shoppingCartRecovery|_[ShoppingCartRecovery](https://github.com/Marjoel/redepay-sdk-php/wiki/ShoppingCartRecovery)_|$settings->setShoppingCartRecovery($shoppingCartRecovery)|

```php
$shoppingCartRecovery = new \RedePay\ShoppingCartRecovery\ShoppingCartRecovery();
$shoppingCartRecovery.setFirstAlert(12); // horas
$shoppingCartRecovery.setSecondAlert(24); // horas
$shoppingCartRecovery.setThirdAlert(48); // horas
$shoppingCartRecovery.setFourthAlert(72); // horas
$shoppingCartRecovery.setLogoUrlAlert("https://www.minhaloja.com.br/logo");

$settings = new \RedePay\Settings\Settings();
$settings.setExpireAt("2029-07-16T19:20:30+01:00");
$settings.setMaxInstallments(3);
$settings.setAttempts(1);
$settings.setShoppingCartRecovery($shoppingCartRecovery);
```