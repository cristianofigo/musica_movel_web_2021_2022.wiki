A visualização da forma de onda de um sample é um dado muito importante para a performance onde se manipula esse sample durante um gesto sonoro.

Existem muitas maneiras de desenhar as formas de ondas, vamos explorar nesse tutorial como carregar um sample usando a biblioteca Tone.js, acessar seu array interno de dados e usar esses números para desenhar a forma de onda.

***

## Desenhando uma forma de onda simples

Nesse primeiro exemplo vamos desenvolver uma visualização simples da forma de onda do sample como
mostra a figura abaixo:

<img src="https://user-images.githubusercontent.com/50990/181266489-c22c34dd-5527-42df-8a54-b0357b64a1fc.png" width="600">

Link para esse exemplo: https://editor.p5js.org/cristianofigo/sketches/LsNvsM5RD

Entendendo o código:

1) O primeiro passo é carregar o sample com uma variável. No caso aqui a variável se chama "musica" e 
faz o carregamento do sample dentro da função "preload" o que garante que a página irá carregar o sample
antes de desenhar ou apresentar as funções para o ususário.

``` javascript
let musica;

function preload(){
  musica = new Tone.Player("faixa8pa.wav").toDestination();
  }

```

2) O segundo passo é criar o canvas e uma cor de fundo com a função "setup".

``` javascript
function setup() {
  createCanvas(220, 150);
  background(220);
 }
```



***


### Referências para comentar:

1) https://editor.p5js.org/cristianofigo/sketches/SFXISdLlk

Esse exemplo usa a p5.sound mas mostra uma maneira eficiente de
desenhar a forma de onda usando a função createGraphics()


2) https://github.com/cwilso/Audio-Buffer-Draw/blob/master/js/audiodisplay.js

Esse exemplo usa a webaudioAPI pura para desenhar em um canvas HTML

3) https://editor.p5js.org/cristianofigo/sketches/LsNvsM5RD

Exemplo básico demonstrando como acessar o array de samples
e desenhar com um função em um loop for

4) https://editor.p5js.org/cristianofigo/sketches/fo01xcJzf

Exemplo mais complexo com mudança de samples e sincronização com 
a sample rate.

``` javascript
var AudioContext = window.AudioContext || window.webkitAudioContext;
var audioCtx = new AudioContext();
let sr = audioCtx.sampleRate;
console.log(sr);`
```

5) https://editor.p5js.org/cristianofigo/sketches/Ngzul678b

Implementar nesse o createGraphics()



