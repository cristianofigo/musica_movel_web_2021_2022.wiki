Material traduzido e adaptado de: [https://compform.net/music/](https://compform.net/music/)

## Projetando um Sintetizador

Sintetizadores criam sons. Que tipo de som queremos criar?

A maioria dos sintetizadores oferece uma grande personalização por meio de parâmetros. Ajustar esses parâmetros permite que você crie uma ampla variedade de sons.

Compare os sons de instrumentos musicais – pianos, guitarras, violinos, bateria. Como esses sons são semelhantes? Como eles são diferentes? Que parâmetros de sintetizador essas diferenças sugerem?

## Timbre

Quando uma nota é tocada em instrumentos diferentes, como piano e violão, a nota soará diferente, mesmo que tenha o mesmo tom, duração e volume. Os instrumentos soam diferentes devido a uma variedade de características: envelope espectral; barulho; atacar, sustentar e decair; vibrato; tremolo; e outros. Consideradas em conjunto, essas características são chamadas de [timbre](https://en.wikipedia.org/wiki/Timbre) ou tom.

Um dos principais elementos para o timbre dos sons criados por um sintetizador é a forma da onda gerada. Por exemplo, uma onda senoidal tem um som nítido e suave e uma onda quadrada tem um som mais forte e vibrante. Instrumentos naturais produzem harmônicos variados, resultando em formas de onda mais complicadas.

![image](https://user-images.githubusercontent.com/50990/171276506-8d420e92-46b3-49e8-b2b9-b60d168f7cb3.png)

## Envelope

Outro fator importante para o som de um instrumento é seu envelope de amplitude, que descreve como o volume do som muda ao longo do tempo. Um piano produz um som que desaparece com o tempo, mas um órgão pode manter uma nota no volume máximo indefinidamente.

Os sintetizadores geralmente permitem controlar esse aspecto do som criado usando um envelope ADSR. Um envelope ADSR é moldado com quatro parâmetros:

O **ataque** controla a rapidez com que o som atinge o volume máximo.

**Decay** controla a rapidez com que o som diminui para seu nível de sustentação.

**Sustain** controla o quão alto é uma nota segurada em relação ao volume máximo alcançado pelo ataque.

**Release** controla quanto tempo o som leva para desaparecer quando a nota não é mais mantida.

![image](https://user-images.githubusercontent.com/50990/171276773-3ee66786-f374-4685-8845-b2a9e9a616f6.png)

## Tipos de Síntese

Há muitas maneiras de sintetizar tons. Algumas das mais comuns são aditiva, subtrativa, modulação de frequência, modulação de amplitude, tabela de ondas e síntese amostrada.

###  Síntese Aditiva

 Combine sinais de onda senoidal simples para criar complexidade. A [teoria de Fourier](https://en.wikipedia.org/wiki/Fourier_series) nos mostra que qualquer forma de onda periódica pode ser gerada pela adição de ondas senoidais de várias frequências e amplitudes.
Confira esse [tutorial interativo](https://www.jezzamon.com/fourier/index.html) sobre a teoria de Fourier.

![image](https://user-images.githubusercontent.com/50990/171277120-09ab90db-7f72-4ecc-a675-c5d774a77d01.png)

### Síntese Subtrativa

  Na síntese subtrativa, um tom com ricos harmônicos é filtrado com filtros de passagem de frequência que subtraem diferentes harmônicos para criar novos timbres. Ondas quadradas e dente de serra têm fortes harmônicos e são frequentemente usadas como fonte na síntese subtrativa. O Minimoog e outros sintetizadores da década de 1970 costumavam usar síntese subtrativa.

### Síntese Wavetable

  Na síntese wavetable a onda não é gerada com uma função periódica ou matemática. Ele é simplesmente armazenado como dados que são usados ​​pelo sintetizador.

### Síntese por amostragem (sampleamento)

  A síntese por amostragem é um tipo de síntese de tabela de ondas em que os dados de onda armazenados são registrados a partir de instrumentos físicos.

### Síntese FM e AM

   Na síntese de FM e AM, simples quadrado, seno ou outros osciladores são encadeados. Isso permite que um oscilador altere a frequência ou amplitude do outro, geralmente a uma taxa maior do que a frequência fundamental que está sendo reproduzida. Isso resulta em efeitos de tremolo e vibrato.

## Tone.js

Os exemplos a seguir usarão a biblioteca Tone.js para sintetizar notas musicais.

> Tone.js é um framework para criar música interativa no navegador. Ele fornece recursos avançados de agendamento, sintetizadores e efeitos e abstrações musicais intuitivas construídas sobre a API de áudio da Web.

[Página da Tone.js](https://tonejs.github.io/)

[Simple synth - Exemplo da Tone.js](https://tonejs.github.io/examples/simpleSynth.html)

Tone.js é muito fácil de começar e bem documentado. Certifique-se de ler a [visão geral](https://tonejs.github.io/), navegar pelos [documentos da API](https://tonejs.github.io/docs/) e ver TODOS os [exemplos](https://tonejs.github.io/examples/). Observando os exemplos, você aprenderá o que a biblioteca pode fazer e também aprenderá bastante sobre diferentes técnicas de síntese. Pelo menos você aprenderá os nomes de técnicas interessantes e parâmetros comuns. Você pode estudar o [código para os exemplos](https://github.com/Tonejs/Tone.js/tree/dev/examples) também. Finalmente, o [Tone.js Wiki](https://github.com/Tonejs/Tone.js/wiki) contém informações conceituais importantes.

O [Arpegiador de Progressão de Acordes](https://codepen.io/jakealbaugh/full/qNrZyw/) muito legal de Jake Albaugh é criado com Tone.js.

## Sintetizadores Tone.js

A biblioteca Tone.js oferece várias opções de sintetizador. O mais simples é `Tone.Synth()`. `Tone.Synth()` emparelha um oscilador que gera um tom e um envelope ADSR que controla seu volume. Embora este seja um sintetizador bastante simples, ele pode criar uma ampla gama de sons.

### Usando Tone.Synth()

Usar `Tone.Synth()` requer apenas algumas linhas de código. Clique abaixo para reproduzir as notas.

[Exemplo 1](https://editor.p5js.org/cristianofigo/sketches/szDJBuTpj)


## Representando + Tocando uma Melodia

Agora que podemos tocar notas musicais individuais, precisamos criar algum código para tocar uma série de notas – uma melodia.
### Como é uma melodia?

Uma melodia é uma série de notas. Que informação é necessária para descrever uma melodia? Como você representaria essa informação no código?

O método `triggerAttackRelease()` nos permite especificar frequências usando notas musicais, agendar notas para iniciar um horário específico e durar uma duração específica. Podemos programar uma música assim:

```   
synth.triggerAttackRelease("G4", "8n", "+0:0:0");
synth.triggerAttackRelease("F#4", "8n", "+0:0:1");
synth.triggerAttackRelease("D#4", "8n", "+0:0:2");
synth.triggerAttackRelease("A3", "8n", "+0:0:3");
synth.triggerAttackRelease("G#3", "8n", "+0:0:4");
synth.triggerAttackRelease("E4", "8n", "+0:0:5");
synth.triggerAttackRelease("G#4", "8n", "+0:0:6");
synth.triggerAttackRelease("C5", "8n", "+0:0:7");
``` 

Isso toca uma música, mas a música é fixa em comandos (hardcoded). Se vamos gerar uma melodia, será útil ter uma estrutura de dados para representá-la. Dessa forma, podemos construir e manipular a melodia como dados e tocá-la quando terminarmos. 

### Nosso formato de melodia

Primeiro vamos descobrir o que precisamos e o que não precisamos. Nossa melodia é uma lista de notas. Usaremos um sintetizador monofônico - não podemos tocar mais de uma nota por vez - então não precisamos de suporte para acordes. Cada nota precisa de um tom e cada nota precisa de uma duração.

### Tom (pitch)

Poderíamos representar nosso tom com a frequência bruta em [hertz](https://en.wikipedia.org/wiki/Heinrich_Hertz): e.g. `261,63`.

Poderíamos usar a [notação científica de pitch](https://en.wikipedia.org/wiki/Scientific_pitch_notation): por exemplo, `C4`.

Poderíamos usar o valor da nota [MIDI](https://en.wikipedia.org/wiki/MIDI): e.g. `60`.

Hertz é um pouco complicado, a notação científica é boa para humanos, mas não para computadores (difícil de manipular com matemática), e as notas MIDI são boas para computadores, mas não para humanos.

<table>
<thead>
<tr>
<th>A1</th>
<th>B♭</th>
<th>B</th>
<th>C2</th>
<th>D♭</th>
<th>D</th>
<th>E♭</th>
<th>E</th>
<th>F</th>
<th>G♭</th>
<th>G</th>
<th>A♭</th>
</tr>
</thead>
<tbody>
<tr>
<td>33</td>
<td>34</td>
<td>35</td>
<td>36</td>
<td>37</td>
<td>38</td>
<td>39</td>
<td>40</td>
<td>41</td>
<td>42</td>
<td>43</td>
<td>44</td>
</tr>
<tr>
<td>55hz</td>
<td>58.2</td>
<td>61.7</td>
<td>65.4</td>
<td>69.3</td>
<td>73.4</td>
<td>77.7</td>
<td>82.4</td>
<td>87.3</td>
<td>92.5</td>
<td>98</td>
<td>103.8</td>
</tr>
</tbody>
</table>

Tone.js aceita frequências e notação de afinação diretamente e fornece funções para trabalhar com MIDI.
```
synth.triggerAttackRelease(55, "8n");
synth.triggerAttackRelease("A1", "8n");
synth.triggerAttackRelease(Tone.Midi(33), "8n");
```
Tone.js também tem funções para manipular notas para que possam ser boas para humanos e ainda muito boas para computadores.

`Tone.Frequency("A4").transpose(3); //"C5"`

Com isso em mente, usaremos a notação científica de pitch em nosso formato de dados.

### Duração

Na notação musical, as durações das notas são geralmente fornecidos em relação ao tempo e compasso da peça: por exemplo. semínimas, meias notas. Tone.js tem uma notação abreviada para isso: 4n -> semínima, 2n -> meia nota. Usaremos essa notação também.

### Notas

As notas têm dois valores: Pitch e duração. Poderíamos usar um objeto {pitch: 60, length: .25} ou um array [60, .25] para representar nossa nota. O objeto é mais explícito, mas o array é mais compacto. Para uma demonstração curta como essa, acho que uma melodia ficará melhor com arrays: vamos usá-los.

`Escolher representar o tom e a duração em um array `[60, .25]` não é semanticamente claro. O array implica que a ordem é importante e é uma boa prática para os elementos em um array terem o mesmo tipo. Um objeto é melhor para uma coleção não ordenada de valores com tipos diferentes. Com array o código que acessa o pitch não ficará claro: `note[0]`; `note [1]`;. Com um objeto ficaria muito mais claro: `note.pitch;` `note.length;` `

### Pausas

As pausas são intervalos entre as notas. Eles têm um comprimento, mas nenhum passo. Poderíamos ter um formato diferente para pausas, ou poderíamos usar notas, mas definir o tom para um valor especial. Para simplificar, vamos usar notas com um valor de afinação especial. Podemos usar 0 ou indefinido para representar uma pausa, mas esses não são semanticamente corretos. Como podemos misturar tipos em JavaScript, podemos usar uma string também: rest.

Também poderíamos codificar a hora de início de cada nota e não incluir pausas em nossa melodia. Se fizéssemos isso, teríamos que ajustar o tempo de tudo quando adicionamos, removemos ou movemos notas.

**Nosso formato**

Aqui está como nossa melodia ficará.

```
// mary had a little lamb
const melody = [
  ["E4", "4n."],
  ["D4", "8n"],
  ["C4", "4n"],
  ["D4", "4n"],

  ["E4", "4n"],
  ["E4", "4n"],
  ["E4", "4n"],

  ["rest", "1m"],
];
```
### Tocando nosso formato de melodia

Os métodos `triggerAttackRelease() `do Tone.js aceitam quatro parâmetros: nota, duração, tempo (opcional) e velocidade (opcional). Este exemplo usa `triggertAttackRelease()` para tocar nossa melodia. Ele percorre as notas e as agenda, mantendo o controle do tempo acumulado em t.

Este exemplo corta 0,1 segundo de cada nota para criar um leve efeito stacatto. Eu acho que isso soa um pouco melhor.

[Exemplo 2](https://editor.p5js.org/cristianofigo/sketches/SGFZ2zm25)

## Gerando uma melodia

Agora temos um formato para representar uma melodia e uma função para tocá-la. Nosso desafio final é o código para gerar um. Ainda não podemos pular para a codificação: precisamos de um plano que possamos traduzir em código. Você não pode escrever código de computador sem primeiro decidir exatamente o que deseja que o computador faça. Você pode tentar, mas acabará tomando as decisões de qualquer maneira. Você apenas os fará à medida que avança, sem um plano.

Uma abordagem que podemos considerar é escolher notas aleatórias e durações aleatórias e colocá-los em uma sequência. Mas isso seria como gerar imagens atribuindo cores aleatoriamente aos pixels: o resultado seria ruído – em mais de um sentido. Não queremos barulho, queremos fazer música.

### Que tipo de melodia queremos?

Uma melodia é uma série organizada de notas, mas como queremos que nossa melodia seja organizada? Que qualidades queremos garantir? Que qualidades queremos deixar ao acaso?

### Nossas características-alvo

*  Vamos usar a tecla C-Major.
*  Vamos usar 4/4 do tempo.
*  Usaremos apenas meias-notas e semínimas.
*  Nenhuma nota será tocada na barra de compasso.
*  Nossa melodia não terá descansos!
*  Nossa melodia terá 4 compassos.
*  Estas medidas terão uma estrutura A B A C.
*  Nossa melodia começará em um lugar aleatório na escala e se moverá para cima e para baixo na escala em passos aleatórios.
*  Nossa melodia deve conter principalmente passos conjuntos (simples): ex. C a D, F a E
*  Nossa melodia deve ter saltos disjuntos ocasionais (maiores): ex. C a E
*  Nossa melodia terminará na tônica: C.

[Exemplo 3](https://editor.p5js.org/cristianofigo/sketches/kUkqTyytZ)

