[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Phone

**negrito**: obrigatório

_Os ```kind``` esperados são: "cellphone", "home" e "business", sendo "cellphone" obrigatório._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$phone->setKind($kind)|
|**number**|_string_|$phone->setNumber($number)|

```php
$cellphone = new \RedePay\Phone\Phone();
$cellphone->setKind("cellphone");
$cellphone->setNumber("11999999999");

$home = new \RedePay\Phone\Phone();
$home->setKind("home");
$home->setNumber("1199999999");

$phones = array();
$phones[] = $cellphone;
$phones[] = $home;
```