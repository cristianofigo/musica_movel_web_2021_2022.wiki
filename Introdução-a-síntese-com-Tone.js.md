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







