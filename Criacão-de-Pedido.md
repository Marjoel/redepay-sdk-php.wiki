[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference($reference)|
|discount|_string_|$order->setDiscount($discount)|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**shipping.cost**|_string_|$shipping.setCost($shippingCost)|
|**shipping.address**|_Address_|$shipping.setAddress($shippingAddress)|
|shipping.address.alias|_string_|$shippingAddress.setAlias($addressAlias)|
|**shipping.address.street**|_string_|$shippingAddress.setAlias($addressAlias)|
|**shipping.address.number**|_string_|$shippingAddress.setNumber($addressNumber)|
|shipping.address.complement|_string_|$shippingAddress.setComplement($addressComplement)|
|**shipping.address.postalCode**|_string_|$shippingAddress.setPostalCode($addressPostalCode)|
|**shipping.address.district**|_string_|$shippingAddress.setDistrict($addressDistric)|
|**shipping.address.city**|_string_|$shippingAddress.setCity($addressCity)|
|**shipping.address.state**|_string_|$shippingAddress.setState($addressState)|
|**items**|_Item[]_|$order->setItems($items)|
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
