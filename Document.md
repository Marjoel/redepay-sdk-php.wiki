[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Documento

**negrito**: obrigatório

_O ```kind``` esperado é: "cpf"._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$document->setKind($kind)|
|**number**|_string_|$document->setNumber($number)|

```php
$document = new \RedePay\Document\Document();
$document->setKind("cpf");
$document->setNumber("56442228533");
$documents = array();
$documents[] = $document;
```