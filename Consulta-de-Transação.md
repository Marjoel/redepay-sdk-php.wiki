### Tópicos:

* [Transação](#transação)
    * [Consulta de transação](#consulta-de-transação)

## Transação
### Consulta de Transação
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
|id|_String_|``` $transaction->getId(); ```|
|creationDate|_string_|``` $transaction->getCreationDate(); ```|
|status|_string_|``` $transaction->getStatus(); ```|
|customerName|_string_|``` $transaction->getCustomerName(); ```|
|customerEmail|_string_|``` $transaction->getCustomerEmail(); ```|
|amount|_string_|``` $transaction->getAmount(); ```|
|discount|_string_|``` $transaction->getDiscount(); ```|
|paymentMethod|_string_|``` $transaction->getPaymentMethod(); ```|
|installments|_string_|``` $transaction->getInstallments(); ```|
|referenceId|_string_|``` $transaction->getReferenceId(); ```|
|tId|_string_|``` $transaction->getTId(); ```|
|shipping|_object_|``` $transaction->getShipping(); ```|
|shipping.cost|string|``` $transaction->getShipping()->getCost(); ```|
|shipping.address|object|``` $transaction->getAddress(); ```|
|shipping.address.alias|string|``` $transaction->getAddress()->getAlias(); ```|
|shipping.address.street|string|``` $transaction->getAddress()->getStreet(); ```|
|shipping.address.number|string|``` $transaction->getAddress()->getNumber(); ```|
|shipping.address.complement|string|``` $transaction->getAddress()->getComplement(); ```|
|shipping.address.postalCode|string|``` $transaction->getAddress()->getPostalCode(); ```|
|shipping.address.district|string|``` $transaction->getAddress()->getDistrict(); ```|
|shipping.address.city|string|``` $transaction->getAddress()->getCity(); ```|
|shipping.address.state|string|``` $transaction->getAddress()->getState(); ```|
|nsu|_string_|``` $transaction->getNsu(); ```|
|items|_array_|``` $transaction->getItems(); ```|
|items.id|_string_|``` $transaction->getItems()[0]->getId(); ```|
|items.description|_string_|``` $transaction->getItems()[0]->getDescription(); ```|
|items.amount|_string_|``` $transaction->getItems()[0]->getAmount(); ```|
|items.quantity|_string_|``` $transaction->getItems()[0]->getQuantity(); ```|
|items.freight|_string_|``` $transaction->getItems()[0]->getFreight(); ```|
|items.discount|_string_|``` $transaction->getItems()[0]->getDiscount(); ```|
|statusHistory|_array_|``` $transaction->getStatusHistory(); ```|
|statusHistory.status|_string_|``` $transaction->getStatusHistory()[0]->getStatus(); ```|
|statusHistory.date|_string_|``` $transaction->getStatusHistory()[0]->getDate(); ```|
|statusHistory.responsible|_string_|``` $transaction->getStatusHistory()[0]->getResponsible(); ```|
|statusHistory.reason|_string_|``` $transaction->getStatusHistory()[0]->getReason(); ```|
|trackingNumber|_string_|``` $transaction->getTrackingNumber(); ```|