# **Tutorial sobre uso da Tone.js e P5.js**

## Preparando o ambiente do editor p5.js

### • Criando conta no editor p5.js online

Existem 2 sites do P5 que são importantes; o primeiro deles é a Home do P5 onde se pode encontrar aulas e códigos com suas explicações e aplicações. O endereço é https://p5js.org/

O segundo site é o editor propriamente dito: Ao entrar no link https://editor.p5js.org/ , no canto superior direito haverá a opção para trocar o idioma, a opção de “Login” e “Sign up”(Figura 1). O “Login” será para entrar em uma conta já existente; para criar uma conta gratuitamente, basta ir na opção “Sign up” (Figura 2). Lá será possível criar uma conta utilizando um e-mail de sua preferência ou utilizando seus dados do Google ou Github.

![](https://i.imgur.com/Hufayrv.png)

_Figura 1_

![](https://i.imgur.com/lHPyOY2.png)

_Figura 2: Opções para criação uma conta;_


### • Editando HTML para inserir a library do Tone.js

Para adicionar a biblioteca Tone.js no P5, primeiro  é necessário acessar o “index.html”(Figura 3) e apagar a linha que contem a biblioteca “p5.sound.js” (Figura 4) e adicionar o seguinte script do Tone.js (Figura 5): 

`<script src="https://cdnjs.cloudflare.com/ajax/libs/tone/13.0.1/Tone.min.js" type="text/javascript"></script>`

Após a adição do script, salve seu projeto e reinicie a página para que o p5 carregue a biblioteca do Tone.js.

![](https://i.imgur.com/7SbUGVF.png)

_Figura 3: Para abrir as opções extras (index.html),
é necessário clicar primeiramente na seta apontada
para o lado esquerdo “<”;_

![](https://i.imgur.com/wMxhRnx.png)

_Figura 4: Linha do “p5.sound.min.js “a ser apagada e substituída;_ 

![](https://i.imgur.com/mldgPDj.png)

_Figura 5: A linha 5 foi substituída; antes era “p5.sound.min.js” e agora é “Tone.min.js”;_

### • Carregando e tocando um áudio

Ao acessar o site do P5 editor (https://editor.p5js.org/), é possível criar um novo projeto indo no canto superior esquerdo e clicando na opção “File” e depois “New” (Figura 6);

![](https://i.imgur.com/JEGGoyf.png)

_Figura 6;_
Para fazer com que um áudio toque em seu projeto, primeiro é necessário fazer o upload do arquivo. Para isso, clique na seta que se encontra ao lado do “Sketch.js” (Figura 3) e ao clicar na opção “Sketch files”, selecione a opção “Upload files” (Figura 7). 
OBS: Essa opção só aparecerá se você estiver com uma conta logada.

![](https://i.imgur.com/sDmS97X.png)
_Figura 7;_

Clique no arquivo “Sketch.js” para ter acesso a escrita das linhas de código. Após fazer o upload, é necessário criar uma variável para este áudio antes da linha “Function Setup  ()”. O código utilizado será “let” para atribuir a função de variável para um nome em específico; utilizaremos o nome “musica” e diremos que é algo “new” (novo) (Figura 8) . OBS: Não precisa colocar o ponto e virgula após o “new”.

``let musica = new``

![](https://i.imgur.com/n5f568l.png)
_Figura 8;_





Para fazer com que um áudio toque em seu projeto, primeiro é necessário fazer o upload do arquivo. Para isso, clique na seta que se encontra ao lado do “Sketch.js” (Figura 3) e ao clicar na opção “Sketch files”, selecione a opção “Upload files” (Figura 7). OBS: Essa opção só aparecerá se você estiver com uma conta logada.


```
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
}
```



[https://editor.p5js.org/](https://editor.p5js.org/)

## Iniciando com Tone.js no editor P5.js__



```
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
}
```



[https://editor.p5js.org/](https://editor.p5js.org/)

## Iniciando com Tone.js no editor P5.js