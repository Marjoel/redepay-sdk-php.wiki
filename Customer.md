[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Customer

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**name**|_string_|$customer->setName("nome")|
|**email**|_string_|$customer->setEmail("email")|
|**documents**|_[Document](https://github.com/Marjoel/redepay-sdk-php/wiki/Document)[]_|$customer->setDocuments($documents)|
|**phones**|_[Phone](https://github.com/Marjoel/redepay-sdk-php/wiki/Phone)[]_|$customer->setPhones($phones)|

```php
$cellphone = new \RedePay\Phone\Phone();
$cellphone.setKind("cellphone");
$cellphone.setNumber("11999999999");
$phones[] = new Array();
$phones[] = $cellphone;

$cpf = new \RedePay\Document\Document();
$cpf.setKind("cpf");
$cpf.setNumber("12345678900");
$documents = new array();
$documents[] = $cpf;

$customer = new \RedePay\Customer\Customer();
$customer->setName("Antonio");
$customer->setEmail("Coutinho");
$customer->setPhones($phones);
$customer->setPhones($documents);
```
