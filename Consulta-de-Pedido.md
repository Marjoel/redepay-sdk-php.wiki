[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

#### Requisição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|
|:--------|:---|:--------|
|**orderId**|_string_|Id de um pedido.|

```php
$order = $RedePay->order()->get("22b1a7d3-eab2-4121-81fd-22914a0e811d");
```

_Em breve mais detalhes_