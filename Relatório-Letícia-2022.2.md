# Relatório 2022.2

Relatório de ações desenvolvidas para o Música Móvel durante o semestre 2022.2, por Leticia Mayni.

### Estudos em estrutura de páginas web com abas

![image](https://user-images.githubusercontent.com/51384440/217018051-ab5d9398-5ccf-4be6-80b1-e7d5daa50d73.png)

No início do semestre 2022.2, engatei em alguns estudos sobre estruturas de páginas web com divisões em abas. A divisão em abas da página pode favorecer a reprodução simultânea de diferentes ações, em que o usuário se deparava com uma interface clara e organizada das sessões disponíveis na  página em questão. O exemplo criado exibe um sequenciador (interface da biblioteca Nexus UI), um canvas do P5.js, em outra aba está a interface de um piano e na última uma sessão exibindo um texto simples. 

> Ir para o código: [Tabs Structure P5, NexusUI and Tone.js](https://editor.p5js.org/llelell/sketches/Qt3qldsrs)

Com o exemplo simples a estrutura em abas funciona bem e como é feita com html e css pode ser amplamente modificada.

> Tutorial: [Criando abas com html, css e javascript](https://editor.p5js.org/llelell/sketches/dDn6tu742)

### Estudo em componentes web: Slider duplo

Estudo sobre a construção de um elemento de interface para selecionar um pedaço em uma faixa de áudio. O slider duplo funciona como um slider comum, porém possuindo duas pontas.

![image](https://user-images.githubusercontent.com/51384440/217023885-5555d66d-8d3e-4cad-ba3c-84f693025d62.png)

O exemplo apresentado é construído com html, css e javascript. A estrutura html fornecendo dois input do tipo "range" `<input type="range"/>`, que serão posteriormente unidos no css e javascript. O css cumpre o papel de estilizar o componente, retirando o estilo padrão do componente slider provido pelos motores de renderização de cada navegador. E o javascript vem para unir os valores de ambos. A área destacada em vermelho no exemplo corresponderia a parte selecionada em uma faixa de áudio hipotética. 

> Ir para o código: [Double range slider (test 1)](https://editor.p5js.org/llelell/sketches/v4lTexZBF)

A criação de um componente html de fato envolvia a configuração dos elementos previamente apresentados (exemplo anterior), dentro de uma classe extentida ao html `class nomeDaClasse extends HTMLElement {}`. Essa classe é chamada após com o customElement e registrada com o método define `customElements.define("nome-do-elemento", nomeDaClasse);`

Infelizmente a criação do elemento se tornou bastante complexa no momento da extração dos valores precisos do slider duplo. Abaixo, o código comentado armazenado na plataforma CodeSandBox:

> Ir para o código: [Double Slider Component](https://codesandbox.io/s/double-slider-component-iz6bfk) (Nota: constantemente apresenta erros).

### Freesound API Key

Durante as reuniões do música móvel, tivemos a ideia de contatar a Freesound para pedir uma chave de API para experimentarmos no desenvolvimento da pesquisa. Mesmo ainda sem saber como realizar essa conexão com a API, a Freesound liberou uma chave que guardei em um arquivo .txt e upei no drive.

> Ir para arquivo: [Freesound API access credentials](https://drive.google.com/file/d/11x_8QrZG3mMWatn2T68rXtZhTazn9yv_/view?usp=sharing)

### Pausa Evento: Processing Community Day 2022

No mês de novembro participei da oficina: Uma introdução à programação criativa com uma introdução à caligrafia e vice-versa, ministrada por Mariana Leal. Mariana demonstrou um exemplo de construção de uma pena de caligrafia no processing. Foi divertido participar :)

![image](https://user-images.githubusercontent.com/51384440/217029492-036201c2-1b2d-464a-9239-6110dcfcce59.png)

### Working with Data and APIs in JavaScript

Iniciei a trilha de vídeos do The Coding Train para entender como funcionam as API's e experimentar programação back-end. A playlist é muito interessante e com exercícios simples é possível ir compreendendo as particularidades desses "diferente modo" de programar, ao qual não estava habituada. São funções, métodos e modos de escrever códigos bem distinto do front-end e mesmo sem uma relação clara com o Música Móvel, resolvi seguir para ver qual era a viabilidade de utilizarmos a API do freesound.

* **Fetch()**

![image](https://user-images.githubusercontent.com/51384440/217040846-2b0e4934-ba34-422f-a651-d79ecde9acac.png)

A `fetch()` API é uma interface para buscar recursos e opera por meio de pedidos e respostas. O exemplo a seguir é um código simples que utiliza a fetch() para buscar uma imagem .png. A operação é simples, mas possui algumas peculiaridades como transformar a resposta em um blob (que é um objeto do tipo arquivo), depois transforma esse blob em um elemento html, assim exibindo no console o status de cada operação, se foi bem sucedida com o método then(), ou catch(), se a operação foi mal sucedida.

> Ir para o código: [Fetch()](https://editor.p5js.org/llelell/sketches/T9JNYoaMZ)

* **Fetch() e Gráfico CSV**

Esse exemplo exibe um gráfico extraídos de uma tabela com as médias climáticas globais em célsius, de 1880 até 2018. Aqui é realizado a mesma operação do exemplo anterior, mas trabalha com dados mais robustos e amplia a resposta para ser exibida em um gráfico animado, parte da biblioteca chart.js.

![image](https://user-images.githubusercontent.com/51384440/217044074-c3b78ddb-2af6-4f7b-a2d5-f4b209a9fa69.png)

> Ir para código: [Fetch and Graph CSV](https://editor.p5js.org/llelell/sketches/D8YZ8cBOL)

* **Json() Onde está o ISS**

O ISS é a Estação Espacial Internacional da Nasa. Existe uma API que fornece a localização em tempo real das coordenadas de onde está o ISS. O exemplo a seguir realiza a extração dos dados dessa API aberta (ou seja, não precisa de uma chave, como a API da Freesound), e exibe as informações utilizando uma biblioteca de mapas interativos, a Leaflet.js.

![image](https://user-images.githubusercontent.com/51384440/217045428-aa975a87-2e22-4580-ab31-dff165f7e077.png)

Com a mesmo exemplo é possível fazer um exemplo que exibe a nossa localização atual. Confira os dois códigos:

> Ir para o código: [Json() Wheres the ISS](https://editor.p5js.org/llelell/sketches/Wa9npL2yX) e [My current location :)](https://editor.p5js.org/llelell/sketches/t0MFH3TEa)

### Salvar Sequenciador

Logo mais para o final do semestre, retornei os exemplos do primeiro ano do projeto onde conseguimos executar um código que salvava os padrões do sequenciador em um arquivo do formato JSON.

![image](https://user-images.githubusercontent.com/51384440/217046392-c7b6567b-dc9b-4420-b73d-eb4b98ead10d.png)

Arquivo JSON desse sequenciador:
`[
  [
    false,
    true,
    false,
    true,
    false,
    true,
    false,
    true
  ],
  [
    true,
    false,
    false,
    false,
    true,
    false,
    false,
    false
  ],
  [
    false,
    false,
    false,
    false,
    false,
    false,
    false,
    false
  ],
  [
    false,
    false,
    false,
    false,
    false,
    false,
    false,
    false
  ]
]`

Para salvar arquivos é relativamente fácil, agora para que os padrões registrados no arquivo JSON sejam lidos pelo sequenciador ao carregados na página ainda é um mistério para mim.

> Ir para o código: [Salvar Sequenciador](https://editor.p5js.org/llelell/sketches/ygUjejivd)

