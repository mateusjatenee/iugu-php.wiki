O objeto Token lhe permite gerar tokens no lado do servidor (não recomendado). Para gerar o Token, é necessário antes instanciar a classe `Token` e depois chamar o método `setCreditCardInfo` com o ID da conta Iugu (`account_id`) e as informações do cartão. Depois disso, só chamar o método `save` para criar o Token.  

Exemplo:  

```php  

<?php  

use Mateusjatenee\Iugu\Iugu;
use Mateusjatenee\Iugu\Resources\Token;

Iugu::setApiKey(getenv('IUGU_API_KEY'));


$token = new Token();

$token->setCreditCardInfo([
    'account_id'         => getenv('IUGU_ACCOUNT_ID'),
    'number'             => '4111111111111111',
    'verification_value' => '123',
    'first_name'         => 'John',
    'last_name'          => 'Doe',
    'month'              => '11',
    'year'               => '2016',
]);

$token->save();  

// you can also chain the save method  | você também pode encadear o método save  

$token->setCreditCardInfo([
    'account_id'         => getenv('IUGU_ACCOUNT_ID'),
    'number'             => '4111111111111111',
    'verification_value' => '123',
    'first_name'         => 'John',
    'last_name'          => 'Doe',
    'month'              => '11',
    'year'               => '2016',
])->save();

// $token->id => '77C2565F6F064A26ABED4255894224F0'

```  

Atributos disponíveis após criação do token:  
`string id` — ID to token  
`bool test` — se o Token foi gerado em um ambiente de teste  
`array extra_info` - array com informações extras como `brand`, `holder_name` e `display_number`.