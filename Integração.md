[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/releases "Rede Pay") para realizar o download da versão estável da SDK.

#### Importando

Importe a SDK para o seu projeto com o comando abaixo, lembrando que ```path/to/``` é o caminho até a SDK.

```php
require_once "path/to/RedePay/Utils/AutoLoader.php";
```

#### Integrando

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|
|:--------|:---|:--------|
|**apiKey**|_string_|Sua API Key do Rede Pay.|

Crie um objeto do Rede Pay como mostrado abaixo, lembrando que ```1e2647ec-4f39-422b-8115-5716f2513423``` é a sua ```API Key``` do Rede Pay que pode ser encontrado no menu ```configurações > chaves de segurança ``` do [portal](https://portal.useredepay.com.br "Rede Pay") do Rede Pay.

```php
$RedePay = new \RedePay\RedePay("1e2647ec-4f39-422b-8115-5716f2513423");
```