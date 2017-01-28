[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Item

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**id**|_string_|$item->setId($id)|
|**description**|_string_|$item->setDescription($description)|
|**amount**|_integer_|$item->setAmount($amount)|
|**quantity**|_integer_|$item->setQuantity($quantity)|
|freight|_integer_|$item->setFreight($freight)|
|discount|_integer_|$item->setDiscount($discount)|

```php
$itemA = new \RedePay\Item\Item();
$itemA->setId("1");
$itemA->setDescription("iPhone 7 256GB");
$itemA->setAmount(500000); // R$ 5.000,00
$itemA->setQuantity(1);
$itemA->setFreight(5000); // R$ 50,00
$itemA->setDiscount(50000); // R$ 500,00

$itemB = new \RedePay\Item\Item();
$itemB->setId(1);
$itemB->setDescription("iPhone 7 128GB");
$itemB->setAmount(400000); // R$ 4.000,00
$itemB->setQuantity(1);
$itemB->setFreight(4000); // R$ 40,00
$itemB->setDiscount(40000); // R$ 400,00

$items = array();
$items[] = $itemA;
$items[] = $itemB;
```