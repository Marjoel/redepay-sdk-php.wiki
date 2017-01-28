[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: ShoppingCartRecovery

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|enable|_boolean_|$shoppingCartRecovery->setEnable($enable)|
|firstAlert|_integer_|$shoppingCartRecovery->setFirstAlert(firstAlert)|
|secondAlert|_integer_|$shoppingCartRecovery->setSecondAlert(secondAlert)|
|thirdAlert|_integer_|$shoppingCartRecovery->setThirdAlert(thirdAlert)|
|fourthAlert|_integer_|$shoppingCartRecovery->setFourthAlert(fourthAlert)|
|logoUrlAlert|_string_|$shoppingCartRecovery->setLogoUrlAlert(logoUrlAlert)|

```php
$shoppingCartRecovery = new \RedePay\ShoppingCartRecovery\ShoppingCartRecovery();
$shoppingCartRecovery->setEnable(true);
$shoppingCartRecovery->setFirstAlert(12); // horas
$shoppingCartRecovery->setSecondAlert(24); // horas
$shoppingCartRecovery->setThirdAlert(48); // horas
$shoppingCartRecovery->setFourthAlert(72); // horas
$shoppingCartRecovery->setLogoUrl("https://www.minhaloja.com.br/logo");
```