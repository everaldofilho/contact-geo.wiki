Welcome to the contact-geo wiki!

# Contexto do desafio:
Nosso contexto de trabalho é locais/geo, então porque não criar um desafio que traga um pouco disso…

## Visão Produto:
Gostaria de ter uma agenda geo espacial, a ideia é eu poder gravar contatos informando o nome, email e CEP, para posteriormente conseguir puxar os contatos mais próximos.

### Inputs

* Nome: Podendo ser o nome completo ou só o primeiro nome, sendo um atributo obrigatório
* Email: Deve ser validado se é um email valido, requerido, unico.
* CEP: Deve sempre conter 8 caracteres, requerido

### Outputs

Agora que tenho meus contatos salvos gostaria de ver quais são os contatos mais próximos de mim, com os seguintes dados:

* Nome
* Email
* Foto
* Endereço (Rua, bairro, cidade)
* Localização (Geo)

### Serviços a Disposição:

Para pegar a foto usando o `Gravatar` 

````php
# Exemplo em PHP
$hash = md5( strtolower( trim( "MyEmailAddress@example.com " ) ) );
$image_url = "https://www.gravatar.com/avatar/{$hash}";
````

Para pegar o endereço usa o `busca CEP` 
````bash
# Request simples GET
https://viacep.com.br/ws/{cep}/json/
````

Para pegar a geo usar o `api.google.maps`
````java
# Exemplo em JAVA, tirado do postman
# {address} = "Rua, Numero, Bairro, Cidade"
OkHttpClient client = new OkHttpClient().newBuilder()
  .build();
Request request = new Request.Builder()
  .url("https://maps.googleapis.com/maps/api/geocode/json?address={address}&key={TokenKey}")
  .method("GET", null)
  .build();
Response response = client.newCall(request).execute();
````

## Arquitetura do Desafio:

https://drive.google.com/file/d/1XilT9fqS3312C8wOAmmfMl_oJXaixMb5/view


### Contratos
contrato de entrada na fila `event_get_geo`


````json
{
    "name": "basss",
    "email": "exemplo@gmail.com",
    "cep": "1093313-212"
}

````

como ficaria o documento salvo no banco. Nome do documento na base contacts.


````json
{
    "name": "basss",
    "foto": "https://www.gravatar.com/avatar/{$hash}",
    "endereco": "rua azul n 32",
    "status": "processing|processed|invalid",
    "geo": {
        "lat": "-131.43113",
        "long": "-131.43113"
    },
    "email": "exemplo@gmail.com",
    "cep": "1093313-212"
}
````