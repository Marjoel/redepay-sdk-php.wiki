[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Address

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|alias|_string_|$address.setAlias($alias)|
|**street**|_string_|$address.setStreet($street)|
|**number**|_string_|$address.setNumber($number)|
|complement|_string_|$address.setComplement($complement)|
|**postalCode**|_string_|$address.setPostalCode($postalCode)|
|**district**|_string_|$address.setDistrict($district)|
|**city**|_string_|$address.setCity($city)|
|**state**|_string_|$address.setState($state)|

```php
$address = new \RedePay\Address\Address();

$address->setAlias("Comercial");
$address->setStreet("Av. Marcos Penteado de Ulhôa Rodrigues");
$address->setNumber("154");
$address->setComplement("Torre Jacarandá");
$address->setPostalCode("06460040");
$address->setDistrict("Tamboré");
$address->setCity("Barueri");
$address->setState("SP");
```