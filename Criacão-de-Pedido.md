[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference("referencia")|
|discount|_string_|$order->setDiscount("desconto")|
|**shipping**|_[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference("referencia")|
|discount|_string_|$order->setDiscount("desconto")|
|**shipping**|_[Shipping](#shipping)_|$order->setShipping($shipping)|
|**items**|_[Item](#shipping)[]_|$order->setItems($items)|
|customer|_[Customer](#shipping)_|$order->setCustomer($customer)|
|settings|_[Settings](#shipping)_|$order->setSettings($settings)|
|urls|_[Url](#shipping)[]_|$order->setUrls($urls)|

#### Shipping

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**shipping.cost**|_string_|$shipping.setCost("custo de envio")|
|**shipping.address**|_Address_|$shipping.setAddress($address)|

#### Shipping -> Address

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**address**|_Address_|$shipping.setAddress($address)|
|address.alias|_string_|$address.setAlias("alias")|
|**address.street**|_string_|$address.setStreet("rua")|
|**address.number**|_string_|$address.setNumber("numero")|
|address.complement|_string_|$address.setComplement("complemento")|
|**address.postalCode**|_string_|$address.setPostalCode("cep")|
|**address.district**|_string_|$address.setDistrict("bairro")|
|**address.city**|_string_|$address.setCity("cidade")|
|**address.state**|_string_|$address.setState("uf")|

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
_|$order->setShipping($shipping)|
|**items**|_Item[]_|$order->setItems($items)|
|customer|_Customer_|$order->setCustomer($customer)|
|settings|_Settings_|$order->setSettings($settings)|
|urls|_Url[]_|$order->setUrls($urls)|

#### Shipping

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**shipping**|_Shipping_|$order->setShipping($shipping)|
|**shipping.cost**|_string_|$shipping.setCost("custo de envio")|
|**shipping.address**|_Address_|$shipping.setAddress($address)|

#### Shipping -> Address

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**address**|_Address_|$shipping.setAddress($address)|
|address.alias|_string_|$address.setAlias("alias")|
|**address.street**|_string_|$address.setStreet("rua")|
|**address.number**|_string_|$address.setNumber("numero")|
|address.complement|_string_|$address.setComplement("complemento")|
|**address.postalCode**|_string_|$address.setPostalCode("cep")|
|**address.district**|_string_|$address.setDistrict("bairro")|
|**address.city**|_string_|$address.setCity("cidade")|
|**address.state**|_string_|$address.setState("uf")|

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
