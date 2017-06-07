Criar requisições HTTP assíncronas que consumam dados de um servidor. Ocean Library possui suporte para requisições HTTP do tipo POST e GET.

Iniciando uma requisição

``` Java
Ocean.newRequest(URL, CALLBACK)
```

_Parâmetros_

* **URL** - A url do servidor (String)
* **CALLBACK** - Um observador para ser avisado quando uma requisição for executada (HttpCallback.PostJSONListener)


_Exemplo_

``` Java
@Override
protected void onCreate(Bundle savedInstanceState){
    
    // Iniciando uma nova requisição
    Ocean.newRequest("http://servidor", callback);
}

Request.RequestListener callback = new Request.RequestListener() {
    @Override
    public void onRequestOk(String response, JSONObject jsonObject, int error) {
        
    }
}
```

_Parâmetros_

* **response** - Uma string com o corpo da mensagem retornado pelo servidor

* **jsonObject** - Objeto JSON com os dados da requisição

  * _data_ - Objeto do tipo JSONArray ou JSONObject

  * _resultFieldHeader_ - JSONObject com os campos do cabeçalho retornado pelo servidor

   Ex: 
``` Java
    JSONArray array = jsonObject.getJSONArray("data"); // Se o servidor retornou um Array. Estrutura [].
    JSONObject object = jsonObject.getJSONObject("data"); // Se o servidor retornou um Object. Estrutura {}.
    JSONObject header = jsonObject.getJSONObject("resultFieldHeader"); // Recupera o cabecalho da requisicao retornando
```

* **error** - Código de erro retornado pelo servidor em caso de erros 
  
    Os códigos são acessados por meio da classe **Request**

  * _NENHUM_ERRO_ - Requisição completada com sucesso
  * _ERROR_CONEXAO_ - Servidor indisponível, não foi possível completar a requisição
  * _ERROR_INESPERADO_ - Ocorreu algum erro durante a requisição, não foi possível completar a requisição
  * _ERROR_SINTAXE_JSON_ - A sintaxe do JSON retornado pelo servidor contém erros

   Ex: 
``` Java
     if( error == Request.NENHUM_ERRO ) // OK
```

**GET**

``` Java
.get().send();
```

_Exemplo_

``` Java
@Override
protected void onCreate(Bundle savedInstanceState){
  Ocean.newRequest("http://servidor", callback).get().send();
}
```

**POST**

``` Java
.post().add(PAR1, VALOR1).add(PAR2, VALOR2).add(PAR3, VALOR3).send();
```

_Exemplo_

``` Java
@Override
protected void onCreate(Bundle savedInstanceState){
  Ocean.newRequest("http://servidor", callback)
   .post()
   .add("par1", "valor1")
   .add("par2", 1)
   .add("parN", 1.0f)
   .send();
}
```

## Upload de arquivos

**Como fazer o Upload de um arquivo**

É possível fazer upload de pdf, imagens, audio, video, qualquer arquivo. Basta enviar os **bytes** do arquivo

_Exemplo_

``` Java

@Override
protected void onCreate(Bundle savedInstanceState){
    
    // Implementacao para recuperar o arquivo
    
    byte[] bitMapData; // Converter o arquivo para recuperar os bytes

    HashMap<String, byte[]> file = new HashMap<>();
    file.put("file.png", bitMapData);

    Ocean.newRequest("http://localhost/servidor", callback)
            .post()
            .add("file", file)
            .send();
}

Request.RequestListener callback = new Request.RequestListener() {
    @Override
    public void onRequestOk(String response, JSONObject jsonObject, int error) {
        
    }
}

```

## Requisições utilizando o HEADER da conexão

**Adicionando parâmetro no HEADER**

É possível adicionar no cabeçalho da requisição parâmetros para enviar para o servidor, tanto **GET** quanto **POST**

``` Java
@Override
protected void onCreate(Bundle savedInstanceState){
  Ocean.newRequest("http://servidor", callback)
   .post()
   .header("par1", "valor1")
   .header("par2", 1)
   .header("parN", 1.0f)
   .send();
}
```

**Recuperando parâmetros do HEADER da requisição depois de completado**

É possível solicitar a biblioteca para trazer no método **onRequestOK** dentro do **jsonObject** parâmetros do cabeçalho

``` Java
@Override
protected void onCreate(Bundle savedInstanceState){
  Ocean.newRequest("http://servidor", callback)
   .post()
   .resultFieldHeader("server")
   .resultFieldHeader("appToken")
   .send();
}

Request.RequestListener callback = new Request.RequestListener() {
    @Override
    public void onRequestOk(String response, JSONObject jsonObject, int error) {
        JSONObject header = jsonObject.getJSONObject("resultFieldHeader"); // Recupera o cabecalho da requisicao retornando
        String mToken = header.getString("appToken");
    }
}

```
