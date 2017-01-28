[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Address

**negrito**: obrigatório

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

```php
$address = new \RedePay\Address\Address();

$address.setAlias("Comercial");
$address.setStreet("Av. Marcos Penteado de Ulhôa Rodrigues");
$address.setComplement("Torre Jacarandá");
$address.setPostalCode("06460040");
$address.setDistrict("Tamboré");
$address.setCity("Barueri");
$address.setState("SP");
```