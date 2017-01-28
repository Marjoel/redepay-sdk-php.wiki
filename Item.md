[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Item

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**id**|_string_|$item->setId("id")|
|**description**|_string_|$item->setDescription("descrição")|
|**amount**|_string_|$item->setAmount("valor")|
|**quantity**|_string_|$item->setQuantity("quantidade")|
|freight|_string_|$item->setFreight("custo de envio")|
|discount|_string_|$item->setDiscount("desconto")|

```php
$itemA = new RedePay\Item\Item();
$itemA->setId("1");
$itemA->setAmount("500000"); // R$ 5.000,00
$itemA->setQuantity("1");
$itemA->setDiscount("50000"); // R$ 500,00
$itemA->setDescription("iPhone 7 256GB");
$itemA->setFreight("5000"); // R$ 50,00

$itemB = new RedePay\Item\Item();
$itemB->setId("1");
$itemB->setAmount("400000"); // R$ 4.000,00
$itemB->setQuantity("1");
$itemB->setDiscount("40000"); // R$ 400,00
$itemB->setDescription("iPhone 7 128GB");
$itemB->setFreight("4000"); // R$ 40,00

$items = new array();
$items[] = $itemA;
$items[] = $itemB;
```

5000,00 5000,00