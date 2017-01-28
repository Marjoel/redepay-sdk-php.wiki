[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: ShoppingCartRecovery

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|enable|_boolean_|$url->setEnable("ativo/inativo")|
|firstAlert|_integer_|$url->setFirstAlert("primeiro alerta")|
|secondAlert|_integer_|$url->setSecondAlert("segundo alerta")|
|thirdAlert|_integer_|$url->setThirdAlert("terceiro alerta")|
|fourthAlert|_integer_|$url->setFourthAlert("quarto alerta")|
|logoUrlAlert|_string_|$url->setLogoUrlAlert("url do logo da loja")|

```php
$shoppingCartRecovery = new \RedePay\ShoppingCartRecovery\ShoppingCartRecovery();
$shoppingCartRecovery.setFirstAlert("12");
$shoppingCartRecovery.setSecondAlert("24");
$shoppingCartRecovery.setThirdAlert("48");
$shoppingCartRecovery.setFourthAlert("72");
$shoppingCartRecovery.setLogoUrlAlert("https://www.minhaloja.com.br/logo");
```