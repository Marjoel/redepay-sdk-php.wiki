[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|
|:--------|:---|:--------|
|**transactionId**|_string_|Id de uma transação.|


```php
$transaction = $RedePay->transaction()->get("11b4a7d6-eab7-4139-82fd-21714a0e811c");
```

#### Resposta

|CAMPO|TIPO|EXEMPLO|
|:----|:---|:------|
|id|_string_|``` $transaction->getId() ```|
|reference|_string_|``` $transaction->getReference() ```|
|status|_string_|``` $transaction->getStatus() ```|
|amount|_string_|``` $transaction->getAmount() ```|
|discount|_string_|``` $transaction->getDiscount() ```|
|creationDate|_string_|``` $transaction->getCreationDate() ```|
|customer|_Customer_|``` $transaction->getCustomer() ```|
|customer.name|_string_|``` $transaction->getCustomer()->getName() ```|
|customer.email|_string_|``` $transaction->getCustomer()->getEmail() ```|
|payment|_Payment_|``` $transaction->getPayment() ```|
|payment.method|_string_|``` $transaction->getPayment()->getMethod() ```|
|payment.cardBrand|_string_|``` $transaction->getPayment()->getCardBrand() ```|
|payment.installments|_string_|``` $transaction->getPayment()->getInstallments() ```|
|shipping|_Shipping_|``` $transaction->getShipping() ```|
|shipping.cost|_string_|``` $transaction->getShipping()->getCost() ```|
|shipping.trackingNumber|_string_|``` $transaction->getShipping()->getTrackingNumber() ```|
|shipping.address|_Address_|``` $transaction->getAddress() ```|
|shipping.address.street|_string_|``` $transaction->getAddress()->getStreet() ```|
|shipping.address.number|_string_|``` $transaction->getAddress()->getNumber() ```|
|shipping.address.complement|_string_|``` $transaction->getAddress()->getComplement() ```|
|shipping.address.zipCode|_string_|``` $transaction->getAddress()->getZipCode() ```|
|shipping.address.district|_string_|``` $transaction->getAddress()->getDistrict() ```|
|shipping.address.city|_string_|``` $transaction->getAddress()->getCity() ```|
|shipping.address.state|_string_|``` $transaction->getAddress()->getState() ```|
|items|_Items[]_|``` $transaction->getItems() ```|
|items.id|_string_|``` $transaction->getItems()[0]->getId() ```|
|items.description|_string_|``` $transaction->getItems()[0]->getDescription() ```|
|items.amount|_string_|``` $transaction->getItems()[0]->getAmount() ```|
|items.quantity|_string_|``` $transaction->getItems()[0]->getQuantity() ```|
|items.freight|_string_|``` $transaction->getItems()[0]->getFreight() ```|
|items.discount|_string_|``` $transaction->getItems()[0]->getDiscount() ```|
|statusHistory|_StatusHistory[]_|``` $transaction->getStatusHistory() ```|
|statusHistory.status|_string_|``` $transaction->getStatusHistory()[0]->getStatus() ```|
|statusHistory.date|_string_|``` $transaction->getStatusHistory()[0]->getDate() ```|