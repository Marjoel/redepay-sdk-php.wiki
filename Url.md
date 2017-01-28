[Clique aqui](https://github.com/Marjoel/redepay-sdk-php/wiki/Integra%C3%A7%C3%A3o) para ver como importar e integrar a SDK em seu projeto.

### Objeto: Phone

**negrito**: obrigatório

_Os ```kind``` esperados são: "redirect", "cancel", "notification" e "orderNotification"._

|PARÂMETRO|TIPO|EXEMPLO|
|:--------|:---|:--------|
|**kind**|_string_|$phone->setKind("tipo")|
|**number**|_string_|$phone->setNumber("número")|

```php
/* define a URL para qual o comprador será direcionado após concluir a compra */
$redirect = new \RedePay\Url\Url();
$redirect.setKind("redirect");
$redirect.setNumber("https://www.minhaloja.com.br/redirect");

/* define a URL para qual o comprador será direcionado após cancelar a compra */
$cancel = new \RedePay\Url\Url();
$cancel.setKind("cancel");
$cancel.setNumber("https://www.minhaloja.com.br/cancel");

/* define a URL para qual a loja receberá callbacks de alterações status das transações */
$notification = new \RedePay\Url\Url();
$notification.setKind("notification");
$notification.setNumber("https://www.minhaloja.com.br/notification");

/* define a URL para qual a loja receberá callbacks de alterações status dos pedidos */
$orderNotification = new \RedePay\Url\Url();
$orderNotification.setKind("orderNotification");
$orderNotification.setNumber("https://www.minhaloja.com.br/order-notification");

$urls = new array();
$urls[] = $redirect;
$urls[] = $cancel;
$urls[] = $notification;
$urls[] = $orderNotification;
```