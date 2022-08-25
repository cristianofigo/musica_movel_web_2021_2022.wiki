A visualização da forma de onda de um sample é um dado muito importante para a performance onde se manipula esse sample durante um gesto sonoro.

Existem muitas maneiras de desenhar as formas de ondas, vamos explorar nesse tutorial como carregar um sample usando a biblioteca Tone.js, acessar seu array interno de dados e usar esses números para desenhar a forma de onda.

O tutorial abaixo presume que você já tenha compreendido como usar o editor online do p5.js (ou qualquer outro editor para escrever
código p5.js) e carregar a biblioteca Tone.js (para isso confira o tutorial em: )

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
Ao invés de usar um caminho (path) ou pasta dentro do projeto, podemos direcionar
o sample para algum link público como por exemplo:

https://ia800602.us.archive.org/30/items/ThomasParkTapeLoops/11a.ogg

(Sample dessa coleção : https://archive.org/download/ThomasParkTapeLoops).

Dessa maneira ficará:

``` javascript
let musica;

function preload(){
  musica = new Tone.Player("https://ia800602.us.archive.org/30/items/ThomasParkTapeLoops/11a.ogg").toDestination();
  }

```


2) O segundo passo é criar o canvas e uma cor de fundo com "background" dentro da função "setup".

``` javascript
function setup() {
  createCanvas(220, 150);
  background(220);
 }
```
Depois de adicionar a função "setup" você pode acessar alguns métodos do objeto Tone.Player através
do console do editor online ou do console do "Developer tools" do browser.
Vá até o console e digite alguns comandos abaixo (digite um por um e escute os resultados).

``` javascript
musica.start();
``` 
``` javascript
musica.stop();
```
``` javascript
musica.reverse = true;
```
``` javascript
musica.reverse = false;
```
Esses comandos acima são métodos da classe Tone.Player como podem ser vistos em: 

https://tonejs.github.io/docs/14.7.77/Player.html

Algumas informações sobre o sample podem ser acessadas digitando no console:

``` javascript
musica.buffer;
```
Podemos acessar a quantidade de samples nesse arquivo:

``` javascript
musica.buffer.length;
```
Ou a duração em segundos:

``` javascript
musica.buffer.duration;
```
A sample rate que esse arquivo foi criado:

``` javascript
musica.buffer.sampleRate;
```
Ou quantos canais de áudio tem nesse arquivo:

``` javascript
musica.buffer.numberOfChannels;
```
Para acessar a lista completa de métodos do "ToneAudioBuffer" que é a classe "core" do objeto Tone.Player acesse:

https://tonejs.github.io/docs/14.7.77/ToneAudioBuffer

3) Desenhar a forma de onda 

Dentro da função "draw" vamos chamar a função "drawBuffer" para desenhar a forma de onda.

``` javascript
function draw() {
  drawBuffer(musica, 200, 100, 10, 20);
}
```
Por enquanto essa solução redesenha continuamente a forma de onda dentro da atualização da função "draw".
Depois veremos como desenhar a forma de onda em um buffer de imagem e redesenhar apenas quando o sample for
alterado.

4) Criando a função "drawBuffer"


Dessa maneira a função completa ficará assim:

``` javascript
function drawBuffer( sample, width, height, offx, offy) {
  let millisecond = millis();
  if (millisecond > 200){
   let data = sample.buffer.getChannelData( 0 );    
    let step = Math.ceil( data.length / width );
    let amp = height / 2;
    for(let i=0; i < width; i++){
        let min = 1.0;
        let max = -1.0;
        for (let j=0; j<step; j++) {
            let datum = data[(i*step)+j]; 
            if (datum < min)
                min = datum;
            if (datum > max)
                max = datum;
        }
        rect(i + offx,(1+min)*amp + offy,1,Math.max(1,(max-min)*amp));
    }
}
}

```
5) Colocando a forma de onda em um buffer com createGraphics():

Link do exemplo: https://editor.p5js.org/cristianofigo/sketches/Q0wRBo5CM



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



