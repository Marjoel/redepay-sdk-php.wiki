[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference("referencia")|
|discount|_string_|$order->setDiscount("desconto")|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**items**|_Item[]_|$order->setItems($items)|
|customer|_Customer_|$order->setCustomer($customer)|
|settings|_Settings_|$order->setSettings($settings)|
|urls|_Url[]_|$order->setUrls($urls)|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**shipping.cost**|_string_|$shipping.setCost("custo de envio")|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**shipping.address**|_Address_|$shipping.setAddress($shippingAddress)|
|shipping.address.alias|_string_|$shippingAddress.setAlias("alias")|
|**shipping.address.street**|_string_|$shippingAddress.setStreet("rua")|
|**shipping.address.number**|_string_|$shippingAddress.setNumber("numero")|
|shipping.address.complement|_string_|$shippingAddress.setComplement("complemento")|
|**shipping.address.postalCode**|_string_|$shippingAddress.setPostalCode("cep")|
|**shipping.address.district**|_string_|$shippingAddress.setDistrict("bairro")|
|**shipping.address.city**|_string_|$shippingAddress.setCity("cidade")|
|**shipping.address.state**|_string_|$shippingAddress.setState("uf")|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**items**|_Item[]_|$order->setItems($items)|
|**items.id**|_string_|$items[0]->setId("id")|
|**items.description**|_string_|$items[0]->setDescription("descrição")|
|**items.amount**|_string_|$items[0]->setAmount("valor")|
|**items.quantity**|_string_|$items[0]->setQuantity("quantidade")|
|items.freight|_string_|$items[0]->setFreight("custo de envio")|
|items.discount|_string_|$items[0]->setDiscount("desconto")|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|customer|_Customer_|$order->setCustomer($customer)|
|**customer.name**|_string_|$customer->setName("nome")|
|**customer.email**|_string_|$customer->setEmail("email")|
|**customer.documents**|_Document[]_|$customer->setDocuments($documents)|
|**customer.documents.kind**|_string_|$documents[0]->setKind("cpf")|
|**customer.documents.number**|_string_|$documents[0]->setNumber("12345678901")|
|**customer.phones**|_Phone[]_|$customer->setPhones($phones)|
|**customer.phones.kind**|_string_|$phones[0]->setKind("cellphone")|
|**customer.phones.number**|_string_|$phones[0]->setNumber("11912345678")|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|settings|_Settings_|$order->setSettings($settings)|

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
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
