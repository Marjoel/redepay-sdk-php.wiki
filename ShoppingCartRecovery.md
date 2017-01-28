[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: ShoppingCartRecovery

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|enable|_boolean_|$shoppingCartRecovery->setEnable("ativo/inativo")|
|firstAlert|_integer_|$shoppingCartRecovery->setFirstAlert("primeiro alerta")|
|secondAlert|_integer_|$shoppingCartRecovery->setSecondAlert("segundo alerta")|
|thirdAlert|_integer_|$shoppingCartRecovery->setThirdAlert("terceiro alerta")|
|fourthAlert|_integer_|$shoppingCartRecovery->setFourthAlert("quarto alerta")|
|logoUrlAlert|_string_|$shoppingCartRecovery->setLogoUrlAlert("url do logo da loja")|

```php
$shoppingCartRecovery = new \RedePay\ShoppingCartRecovery\ShoppingCartRecovery();

$shoppingCartRecovery.setFirstAlert(12); // horas
$shoppingCartRecovery.setSecondAlert(24); // horas
$shoppingCartRecovery.setThirdAlert(48); // horas
$shoppingCartRecovery.setFourthAlert(72); // horas
$shoppingCartRecovery.setLogoUrlAlert("https://www.minhaloja.com.br/logo");
```