[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**tracking**|_[Tracking](https://github.com/Marjoel/redepay-sdk-php/wiki/Tracking)_|$RedePay->transaction->create($tracking, $transactionId)|
|**transactionId**|_[Item](https://github.com/Marjoel/redepay-sdk-php/wiki/Item)[]_|$RedePay->transaction->create($tracking, $transactionId)|

#### Exemplo

```php
$tracking = new \RedePay\Tracking\Tracking();
$tracking->setCode("DM999999999BR");

$RedePay->tracking()->delete($tracking, "11b4a7d6-eab7-4139-82fd-21714a0e811c");
```