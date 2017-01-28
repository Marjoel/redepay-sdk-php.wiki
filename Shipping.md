[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Shipping

**negrito**: obrigatório

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**cost**|_string_|$shipping.setCost($cost)|
|**address**|_[Address](https://github.com/Marjoel/redepay-sdk-php/wiki/Address)_|$shipping.setAddress($address)|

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

$shipping = new \RedePay\Shipping\Shipping();
$shipping->setCost(5000); // R$ 50,00
$shipping->setAddress($address);
```
