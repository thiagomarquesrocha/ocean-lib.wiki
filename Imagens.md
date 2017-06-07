# Imagens

Ocean Library possui suporte para execução e tratamento de imagens sincronizando com views e otimizando o carregamento quando for necessário trabalhar com imagens externas como URL's ou imagens locais como Uri's.

Para o tratamento de imagens a lib possui suporte para três formatos de imagens, sendo eles o **ID**, **URI** ou uma **URL**. Todos os formatos a imagem será carregada dentro de um ImageView.

Todas as imagens são processadas de forma assíncrona, de forma que evite os famosos "gargalos" de memórias e as "travadinhas" do seu app quando estiver processando imagens, seja elas locais ou externas.

Para iniciar o módulo da imagem:

``` Java 
Ocean.glide(context);
```

Que tipo de imagem você deseja carregar, do tipo **ID**, **URI** ou uma **URL**.

``` Java 
.load(ID | URI | URL)
```

_Exemplo_

``` Java 
Ocean.glide(context).load(ID | URI | URL)
```

Escolher o tipo de imagem que será processada. Existe dois tipos **Bitmap** ou **Bytes**

``` Java 
.build(GlideRequest.BITMAP)
```

_Exemplo_

``` Java 
Ocean.glide(context)
   .load(ID | URI | URL)
   .build(GlideRequest.BITMAP);
```

Redimensionar a imagem final

``` Java 
.resize(WIDTH, HEIGHT)
```

_Exemplo_

``` Java 
Ocean.glide(context)
   .load(ID | URI | URL)
   .build(GlideRequest.BITMAP)
   .resize(WIDTH, HEIGHT); // Tamanho em pixel
```

Imagem em círculo

``` Java 
.circle()
```

_Exemplo_

``` Java 
Ocean.glide(context)
   .load(ID | URI | URL)
   .build(GlideRequest.BITMAP)
   .resize(WIDTH, HEIGHT) // Tamanho em pixel
   .circle();
```

### Bitmap

Carregar em um ImageView

``` Java 
.into(ImageView);
```

_Exemplos_

**URL**

``` Java 
Ocean.glide(context)
             .load("http://revista.oceanmanaus.com/oceanbook/moodle2.jpg")
             .build(GlideRequest.BITMAP)
             .resize(width, height) // Tamanho em pixel
             .into(ImageView);
```

**URI**

``` Java 
Ocean.glide(context)
             .load(Uri.parse("/sdcard/cats.jpg"))
             .build(GlideRequest.BITMAP)
             .resize(WIDTH, HEIGHT); // Tamanho em pixel
             .into(ImageView);
```

**ID**

``` Java 
Ocean.glide(context)
             .load(R.mipmap.ic_launcher)
             .build(GlideRequest.BITMAP)
             .resize(WIDTH, HEIGHT) // Tamanho em pixel
             .into(ImageView);
```

**Callback**

Delegar um observador para receber o bitmap da imagem quando ela estiver pronto para uso

``` Java 
.addDelegateImageBitmap(new ImageDelegate.BitmapListener() {
      @Override
      public void createdImageBitmap(Bitmap imageBitmap) {
          // Bitmap pronto para uso              
      }
})
```

_Exemplos_

``` Java 
Ocean.glide(context)
            .load("http://revista.oceanmanaus.com/oceanbook/moodle2.jpg")
            .build(GlideRequest.BITMAP)
            .resize(width, height) // Tamanho em pixel
            .addDelegateImageBitmap(new ImageDelegate.BitmapListener() {
                @Override
                public void createdImageBitmap(Bitmap imageBitmap) {
                     // Bitmap pronto para uso               
                }
            })
            .into(ImageView);
```

### Bytes

Carregar somente os bytes da imagem

``` Java 
.toBytes(WIDTH, HEIGHT) // Tamanho em pixel
```

_Exemplos_

**URL**

``` Java 
Ocean.glide(context)
             .load("http://revista.oceanmanaus.com/oceanbook/moodle2.jpg")
             .build(GlideRequest.BYTES)
             .toBytes(WIDTH, HEIGHT); // Tamanho em pixel
```

**URI**

``` Java 
Ocean.glide(context)
             .load(Uri.parse("/sdcard/cats.jpg"))
             .build(GlideRequest.BYTES)
             .toBytes(WIDTH, HEIGHT); // Tamanho em pixel
```

**ID**

``` Java 
Ocean.glide(context)
             .load(R.mipmap.ic_launcher)
             .build(GlideRequest.BYTES)
             .toBytes(WIDTH, HEIGHT); // Tamanho em pixel
```

**Callback** 

Delegar um observador para receber os bytes da imagem quando eles estiverem pronto para uso


``` Java 
.addDelegateImageBytes(new ImageDelegate.BytesListener() {
      @Override
      public void createdImageBytes(byte[] data) {
         // Bytes pronto para ser usado               
      }
})
```

_Exemplo_

``` Java 
Ocean.glide(context)
            .load(R.mipmap.ic_launcher)
            .build(GlideRequest.BYTES)
            .addDelegateImageBytes(new ImageDelegate.BytesListener() {
                @Override
                public void createdImageBytes(byte[] data) {
                   // Bytes pronto para ser usado                 
                }
            })
            .toBytes(WIDTH, HEIGHT); // Tamanho em pixel
```
