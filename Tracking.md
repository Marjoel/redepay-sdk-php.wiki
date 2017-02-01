[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Tracking

**negrito**: obrigatório

_As ```reason``` esperadas são: "BAD_TRACKING_NUMBER", "PACKAGE_RETURNED", "PACKAGE_LOST", "TRANSACTION_REVERTED", "TRANSACTION_CHERGED_BACK" e "OTHER_REASONS"._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|code|_string_|$tracking.setCode($code)|
|reason|_string_|$tracking.setReason($reason)|

```php
$tracking = new \RedePay\Tracking\Tracking();

$tracking->setCode("DM999999999BR"); // to create
$tracking->setReason("BAD_TRACKING_NUMBER"); // to delete
```