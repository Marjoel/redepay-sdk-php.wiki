[<p align="center"><img src="https://stc.useredepay.com.br/portal/assets/institucional/img/logo.svg" width="90%"/></p>](https://www.useredepay.com.br "Rede Pay")

<p align="center">Documentação da SDK de Integração do Rede Pay - PHP</p>

```Importante! Esta SDK é opensource e não possui vínculo com a Rede ou Itaú.```

### Importante
- [Clique aqui](https://github.com/Marjoel/redepay-sdk-php/releases "Rede Pay") para realizar o download da versão estável da SDK.
- Importe a SDK com o comando abaixo, lembrando que ```path/to/``` é o caminho para chegar até a SDK.

```php
require_once "path/to/RedePay/Utils/AutoLoader.php";
```

- Crie um objeto do Rede Pay como mostrado abaixo, lembrando que ```1e2647ec-4f39-422b-8115-5716f2513423``` é a sua ```API Key``` do Rede Pay que pode ser encontrado no menu ```configurações > chaves de segurança ``` do [portal](https://portal.useredepay.com.br "Rede Pay") do Rede Pay.

```php
$RedePay = new \RedePay\RedePay("1e2647ec-4f39-422b-8115-5716f2513423");
```

## Índice

* [Importante](#importante)
* Recursos
    * [[Criação de Pedido]]
    * [[Consulta de Pedido]]
    * [[Consulta de Transação]]