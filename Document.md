[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Documento

**negrito**: obrigatório

_O ```kind``` esperados é: "cpf"._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$document->setKind("tipo do documento")|
|**number**|_string_|$document->setNumber("número do documento")|

```php
$cpf = new \RedePay\Document\Document();
$cpf.setKind("cpf");
$cpf.setNumber("12345678900");

$documents = new array();
$documents[] = $cpf;
```