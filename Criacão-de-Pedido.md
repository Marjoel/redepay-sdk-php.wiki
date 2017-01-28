[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**reference**|_string_|$order->setReference("referencia")|
|discount|_string_|$order->setDiscount("desconto")|
|**shipping**|_[Shipping](#shipping)_|$order->setShipping($shipping)|
|**items**|_[Item](#item)[]_|$order->setItems($items)|
|customer|_[Customer](#customer)_|$order->setCustomer($customer)|
|settings|_[Settings](#settings)_|$order->setSettings($settings)|
|urls|_[Url](#url)[]_|$order->setUrls($urls)|

#### Shipping

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**cost**|_string_|$shipping.setCost("custo de envio")|
|**address**|_[Address](#address)_|$shipping.setAddress($address)|

#### Address

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|alias|_string_|$address.setAlias("alias")|
|**street**|_string_|$address.setStreet("rua")|
|**number**|_string_|$address.setNumber("numero")|
|complement|_string_|$address.setComplement("complemento")|
|**postalCode**|_string_|$address.setPostalCode("cep")|
|**district**|_string_|$address.setDistrict("bairro")|
|**city**|_string_|$address.setCity("cidade")|
|**state**|_string_|$address.setState("uf")|

#### Item

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**id**|_string_|$item->setId("id")|
|**description**|_string_|$item->setDescription("descrição")|
|**amount**|_string_|$item->setAmount("valor")|
|**quantity**|_string_|$item->setQuantity("quantidade")|
|freight|_string_|$item->setFreight("custo de envio")|
|discount|_string_|$item->setDiscount("desconto")|

#### Customer

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**name**|_string_|$customer->setName("nome")|
|**email**|_string_|$customer->setEmail("email")|
|**documents**|_[Document](#document)[]_|$customer->setDocuments($documents)|
|**phones**|_[Phone](#phone)[]_|$customer->setPhones($phones)|

#### Document

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$document->setKind("cpf")|
|**number**|_string_|$document->setNumber("12345678901")|

#### Phone

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$phone->setKind("cellphone")|
|**number**|_string_|$phone->setNumber("11912345678")|

#### Settings

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|expireAt|_string_|$settings->setExpireAt("2029-07-16T19:20:30+01:00")|
|**maxInstallments**|_string_|$settings->setMaxInstallments("máximo de parcelas")|
|attempts|_string_|$settings->setAttempts("número de tentativas")|
|shoppingCartRecovery|_[ShoppingCartRecovery](#shoppingcartrecovery)_|$settings->setShoppingCartRecovery($shoppingCartRecovery)|



```php
$newOrder = $RedePay->order()->create($order);
```
#### Resposta

|CAMPO|TIPO|EXEMPLO|
|:----|:---|:------|
|id|_string_|``` $newOrder->getId() ```|
|creationDate|_string_|``` $newOrder->getCreationDate() ```|
|reference|_string_|``` $newOrder->getReference() ```|
