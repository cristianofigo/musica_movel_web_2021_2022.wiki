- Integração wavesurfer.js com Tone.js

https://editor.p5js.org/cristianofigo/sketches/GkH0JOrQ0

Entendendo o código:

1) Em index.html, dentro de <head> devemos chamar as bibliotecas:

```html
<script src="https://unpkg.com/wavesurfer.js"></script>
  <script src="https://unpkg.com/wavesurfer.js/dist/plugin/wavesurfer.regions.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js" integrity="sha512-jduERlz7En1IUZR54bqzpNI64AbffZWR//KJgF71SJ8D8/liKFZ+s1RxmUmB+bhCnIfzebdZsULwOrbVB5f3nQ==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
```
A ordem deve ser: wavesurfer.js, depois o plugin wavesurfer.regions (para criar as regiões de fatias de áudio) e por fim
a Tone.js pois será com ela que faremos o motor de sequenciamento de fatias de áudio.

2) Dentro de <body> devemos criar uma div com o container da forma de onda (linha 20):

```html
<div id="waveform"></div>
```
3) Devemos criar a instância do objeto Wavesurfer (em js dentro da tag <script> linha 29 - 34) :

```javascript
var wavesurfer = WaveSurfer.create({
            container: '#waveform',
          plugins: [
        WaveSurfer.regions.create({
            regionsMinLength: 2,
            regions: [
                 {
                    start: 5,
                    end: 9,
                    loop: false,
                    color: 'hsla(200, 50%, 70%, 0.4)',
                    minLength: 1,
                    maxLength: 5,
                }
            ],
            dragSelection: {
                slop: 5
            }
        })
    ],
            waveColor: '#940FB9',
            progressColor: '#EC8DC4',
            barWidth: 3,
            responsive: true,
            hideScrollbar: true,
            barRadius: 3
        });
        wavesurfer.load('https://ia804506.us.archive.org/31/items/organismos/DuetoDeOrganismos.ogg');
```

4) Podemos executar a região da fatia de áudio com os comandos:

```javascript
wavesurfer.play(
wavesurfer.regions.params.regions[0].start,
wavesurfer.regions.params.regions[0].end);
```

5) Podemos sequenciar a execução da região de áudio com Tone.js:

```javascript
Tone.Transport.scheduleRepeat((time) => {
wavesurfer.play(
wavesurfer.regions.params.regions[0].start,
wavesurfer.regions.params.regions[0].end); 
    }, "2m");
Tone.Transport.start();
```
6) Adicionando mais uma track e redefinindo a diagramação do CSS:

https://editor.p5js.org/cristianofigo/sketches/jHKn3oL9e

7) Exemplo bem comentado sobre diferentes possibilidades com wavesurfer:

https://observablehq.com/d/76df91d9d5788f55

8) exemplo mais simples e comentado:

https://editor.p5js.org/cristianofigo/sketches/cRdeoZ-ah

9) Exemplo com 2 canais diferentes

https://editor.p5js.org/cristianofigo/sketches/o21P2nZoE

TODO:
- deixar independente os botões de play e pause de cada canal
- organizar os tamanhos de botões via CSS
