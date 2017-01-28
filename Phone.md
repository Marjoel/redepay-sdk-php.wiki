[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Phone

**negrito**: obrigatório

_Os ```kind``` esperados são: "cellphone", "home" e "business", sendo "cellphone" obrigatório._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$phone->setKind("tipo")|
|**number**|_string_|$phone->setNumber("número")|

```php
$phone = new \RedePay\Phone\Phone();

$phone.setKind("cellphone"); // cellphone, home, business
$phone.setNumber("11999999999");
```