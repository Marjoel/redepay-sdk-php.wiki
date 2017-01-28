[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference("referencia")|
|discount|_string_|$order->setDiscount("desconto")|
|**shipping**|_[Shipping](https://github.com/Marjoel/redepay-sdk-php/wiki/Shipping)_|$order->setShipping($shipping)|
|**items**|_[Item](https://github.com/Marjoel/redepay-sdk-php/wiki/Item)[]_|$order->setItems($items)|
|customer|_[Customer](https://github.com/Marjoel/redepay-sdk-php/wiki/Customer)_|$order->setCustomer($customer)|
|settings|_[Settings](https://github.com/Marjoel/redepay-sdk-php/wiki/Settings)_|$order->setSettings($settings)|
|urls|_[Url](https://github.com/Marjoel/redepay-sdk-php/wiki/Url)[]_|$order->setUrls($urls)|

```php
$newOrder = $RedePay->order()->create($order);
```
#### Resposta

|CAMPO|TIPO|EXEMPLO|
|:----|:---|:------|
|id|_string_|``` $newOrder->getId() ```|
|creationDate|_string_|``` $newOrder->getCreationDate() ```|
|reference|_string_|``` $newOrder->getReference() ```|
