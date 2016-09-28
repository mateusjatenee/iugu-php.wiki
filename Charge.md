Efetua uma transação a partir de um token. É recomendado que o Token seja gerado no front-end com o Iugu.js.   

Exemplo de uso:   

```php   

use Mateusjatenee\Iugu\Resources\Charge;



Iugu::setApiKey('SUA API KEY');


$charge = new Charge();

$token->setInformation([

]);


// se for usar boleto bancário, antes invoque o método setBankSlip e não passe token algum

$charge->setBankSlip();

$charge->setInformation([
    'email' => 'teste@superteste.abc',
    'items' => [
        'description' => 'Item Teste',
        'quantity' => '1',
        'price_cents' => '100',
    ],
    'payer' => [
            'name' => 'John Doe',
            'phone_prefix' => '11',
            'phone' => '1000',
            'email' => 'john@doe.com',
            'address' => [
                'street' => 'Rua Tal',
                'number' => '700',
                'city' => 'São Paulo',
                'state' => 'SP',
                'country' => 'Brasil',
                'zip_code' => '12122-00',
            ],	
    ]
])->charge();  

```

### Exemplo de retorno cartão:   

```json   
{
    "success": true,
    "message": "Autorizado",
    "invoice_id": "53B53D39F7AD44C4B8B873E15F067193"
}
```   

### Exemplo de retorno boleto:   
```json   
{
    "errors": {},
    "url": "http://url_do_boleto",
    "success": true,
    "invoice_id": "53B53D39F7AD44C4B8B873E15F067193"
}
```