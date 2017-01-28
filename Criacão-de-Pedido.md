[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference($reference)|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**shipping.cost**|_string_|$shipping.setCost($shippingCost)|
|**shipping.address**|_Address_|$shipping.setAddress($shippingAddress)|
|shipping.address.alias|_string_|$shippingAddress.setAlias($shippingAddressAlias)|
|**items**|_Item[]_|$order->setItems($items)|
|discount|_string_|$order->setDiscount($discount)|
|customer|_Customer_|$order->setCustomer($customer)|
|settings|_Settings_|$order->setSettings($settings)|
|urls|_Url[]_|$order->setUrls($urls)|

```php
$newOrder = $RedePay->order()->create($order);
```
#### Resposta

|CAMPO|TIPO|EXEMPLO|
|:----|:---|:------|
|id|_string_|``` $newOrder->getId() ```|
|creationDate|_string_|``` $newOrder->getCreationDate() ```|
|reference|_string_|``` $newOrder->getReference() ```|
