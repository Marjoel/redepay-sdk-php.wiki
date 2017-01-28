[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Customer

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**name**|_string_|$customer->setName($name)|
|**email**|_string_|$customer->setEmail($email)|
|**documents**|_[Document](https://github.com/Marjoel/redepay-sdk-php/wiki/Document)[]_|$customer->setDocuments($documents)|
|**phones**|_[Phone](https://github.com/Marjoel/redepay-sdk-php/wiki/Phone)[]_|$customer->setPhones($phones)|

```php
$cellphone = new \RedePay\Phone\Phone();
$cellphone->setKind("cellphone");
$cellphone->setNumber("11999999999");
$phones = array();
$phones[] = $cellphone;

$document = new \RedePay\Document\Document();
$document->setKind("cpf");
$document->setNumber("56442228533");
$documents = array();
$documents[] = $document;

$customer = new \RedePay\Customer\Customer();
$customer->setName("Antonio");
$customer->setEmail("email@email.com");
$customer->setPhones($phones);
$customer->setDocuments($documents);
```
