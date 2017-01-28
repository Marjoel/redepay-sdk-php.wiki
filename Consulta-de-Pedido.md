[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|
|:--------|:---|:--------|
|**orderId**|_string_|Id de um pedido.|

```php
$order = $RedePay->order()->get("22b1a7d3-eab2-4121-81fd-22914a0e811d");
```

#### Resposta

|CAMPO|TIPO|EXEMPLO|
|:----|:---|:------|
|id|_string_|``` $order->getId() ```|
|reference|_string_|``` $order->getReference() ```|
|status|_string_|``` $order->getStatus() ```|
|amount|_string_|``` $order->getAmount() ```|
|discount|_string_|``` $order->getDiscount() ```|
|customer|_object_|``` $order->getCustomer() ```|
|customer.name|_string_|``` $order->getCustomer()->getName() ```|
|customer.email|_string_|``` $order->getCustomer()->getEmail() ```|
|shipping|_object_|``` $order->getShipping() ```|
|shipping.cost|_string_|``` $order->getShipping()->getCost() ```|
|shipping.trackingNumber|_string_|``` $order->getShipping()->getTrackingNumber() ```|
|shipping.address|object|``` $order->getAddress() ```|
|shipping.address.street|_string_|``` $order->getAddress()->getStreet() ```|
|shipping.address.number|_string_|``` $order->getAddress()->getNumber() ```|
|shipping.address.complement|_string_|``` $order->getAddress()->getComplement() ```|
|shipping.address.zipCode|_string_|``` $order->getAddress()->getZipCode() ```|
|shipping.address.district|_string_|``` $order->getAddress()->getDistrict() ```|
|shipping.address.city|_string_|``` $order->getAddress()->getCity() ```|
|shipping.address.state|_string_|``` $order->getAddress()->getState() ```|
|items|_array_|``` $order->getItems() ```|
|items.id|_string_|``` $order->getItems()[0]->getId() ```|
|items.description|_string_|``` $order->getItems()[0]->getDescription() ```|
|items.amount|_string_|``` $order->getItems()[0]->getAmount() ```|
|items.quantity|_string_|``` $order->getItems()[0]->getQuantity() ```|
|items.freight|_string_|``` $order->getItems()[0]->getFreight() ```|
|items.discount|_string_|``` $order->getItems()[0]->getDiscount() ```|
|statusHistory|_array_|``` $order->getStatusHistory() ```|
|statusHistory.status|_string_|``` $order->getStatusHistory()[0]->getStatus() ```|
|statusHistory.date|_string_|``` $order->getStatusHistory()[0]->getDate() ```|
|statusHistory.responsible|_string_|``` $order->getStatusHistory()[0]->getResponsible() ```|
|statusHistory.reason|_string_|``` $order->getStatusHistory()[0]->getReason() ```|
|transactionHistory|_array_|``` $order->getTransactionHistory() ```|
|transactionHistory.id|_string_|``` $order->getTransactionsHistory()[0]->getId() ```|
|transactionHistory.status|_string_|``` $order->getTransactionHistory()[0]->getStatus() ```|
|transactionHistory.date|_string_|``` $order->getTransactionHistory()[0]->getDate() ```|
|reversalHistory|_array_|``` $order->getReversalHistory() ```|
|reversalHistory.value|_string_|``` $order->getReversalHistory()[0]->getValue() ```|
|reversalHistory.date|_string_|``` $order->getReversalHistory()[0]->getDate() ```|
