Exemplo por Leticia Mayni: https://editor.p5js.org/llelell/sketches/Qt3qldsrs

### 1. Estruturando o HTML

Começamos pela estrutura básica do documento HTML, que contém a definição do documento em `<!DOCTYPE html>`, a tag `<head></head>`, cabeçalho do nosso documento e em seguida a tag `<body></body>`, representando o corpo do documento. Dessa forma, o arquivo ficará estruturado dessa maneira:

``` html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
  </head>

  <body></body>
</html>
       
```
> Nota: a tag `<meta charset="UTF-8" />` serve para comunicar o formato de codificação de caracteres para o navegador.

> Nota: a tag `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">` auxilia no modo de exibição da página em diferentes proporções de tela
 
### 2. Iniciando a criação das abas

Dentro do corpo do documento `<body></body>`, definimos uma `<div></div>` para agrupar todos os elementos que farão parte da estrutura em abas. Para essa div, definimos um nome de classe. O class é um atributo global que facilita o acesso dos elementos através do CSS ou Javascript. Sendo um atributo, o class é definido dentro da tag da seguinte forma:

``` html
<body>
  <div class="abas"></div>
</body>

```

Observando o exemplo, percebe-se que a estrutura é dividida em dois grandes blocos. Existe uma barra lateral (em amarelo) que permite selecionarmos uma aba específica. E a direita temos a exibição do conteúdo da aba selecionada (em roxo). 
![image](https://user-images.githubusercontent.com/51384440/187049343-86118f11-5b7f-48c4-b629-eca67cee265f.png)

Como cada bloco possui seus distintos elementos, podemos agrupar seus elementos também em divs distintas. Sendo assim, a nossa div anterior "abas" passa a ser uma "div mãe", que irá alocar outras divs, ou seja, grupos de elementos parte da construção das estrutura em abas. Vejamos no código abaixo:

``` html
<body>
  <div class="abas">
    <div class="abas-barra-navegacao"></div>
  </div>
</body>

```

Utilizaremos a `<div class="abas-barra-navegacao"></div>` para construção da barra de navegação da nossa página. Para compor a nossa barra de navegação, criaremos botões para que possamos interagir com o conteúdo. Definimos a tag `<button></button>` dentro da div da barra de navegação, para que os botões fiquem agrupados corretamente.

``` html
<body>
  <div class="abas">
    <div class="abas-barra-navegacao">
      <button class="botao-aba">Aba #1</button>
      <button class="botao-aba">Aba #2</button>
      <button class="botao-aba">Aba #3</button>
    </div>
  </div>
</body>

```
> Nota: Como os botões das abas irão seguir um mesmo padrão de estilização e funcionalidade, definimos classes iguais, pois assim receberão os mesmas características de maneira uniforme.

Para cada um desses botões precisamos dizer qual painel de conteúdo irá ser exibido. De modo bem simples, o botão #1 exibirá o conteúdo #1, o botão #2 exibirá o conteúdo #2 e sucessivamente. Para isso utilizaremos uma funcionalidade bastante interessante do HTML5, o **atributo data**. Os atributos globais data nos permitem armazenar informações extras nas nossas tags html que podem ser acessadas facilmente através do CSS e do JavaScript. A sintaxe não é complicada e para o nosso modelo faremos da seguinte forma:

``` html
<body>
  <div class="abas">
    <div class="abas-barra-navegacao">
      <button class="botao-aba" data-para-aba="1">Aba #1</button>
      <button class="botao-aba" data-para-aba="2">Aba #2</button>
      <button class="botao-aba" data-para-aba="3">Aba #3</button>
    </div>
  </div>
</body>

```

Qualquer atributo que inicie com `data-` é um atributo data.
> Nota: leia mais sobre o atributo data em: [Utilizando data attributes - mnd web docs](https://developer.mozilla.org/pt-BR/docs/Learn/HTML/Howto/Use_data_attributes)

Essa é a prévia do nosso modelo até então:

![image](https://user-images.githubusercontent.com/51384440/187306883-6d8a8422-5d0b-4ce0-940d-ae43b7c7134e.png)

A próxima parte da estruturação do html é justamente a construção do bloco de exibição de conteúdos das abas. Seguindo o mesmo princípio da criação de uma div para alocar os elementos da barra de navegação, criaremos uma nova div para alocar os conteúdos de cada aba individualmente. Vejamos abaixo:

``` html
<body>
  <div class="abas">
    <div class="abas-barra-navegacao">
      <button class="botao-aba" data-para-aba="1">Aba #1</button>
      <button class="botao-aba" data-para-aba="2">Aba #2</button>
      <button class="botao-aba" data-para-aba="3">Aba #3</button>
    </div>
    <div class="abas-conteudo"></div>
  </div>
</body>

```

Ou seja, cada `<div class="abas-conteudo"></div>` criada vai conter um conteúdo específico que será associado a uma das abas previamente criadas. Como exemplo de conteúdo, podemos começar colocando um pequeno bloco de texto dentro da div com a tag `<p></p>` de parágrafo:

``` html
<body>
  <div class="abas">
    <div class="abas-barra-navegacao">
      <button class="botao-aba" data-para-aba="1">Aba #1</button>
      <button class="botao-aba" data-para-aba="2">Aba #2</button>
      <button class="botao-aba" data-para-aba="3">Aba #3</button>
    </div>
    <div class="abas-conteudo">
      <p>Podemos agora compreender de uma maneira nova a relação entre criação e
         resistência da qual falava Deleuze. Há, em cada ato de criação, algo que resiste
         e se opõe à expressão. Resistir, do latim sisto, significa etimologicamente “deter,
         manter parado”, ou “deter-se”. Esse poder que retém e detém a potência no seu
         movimento em direção ao ato é a impotência, a potência-de-não. A potência é,
         portanto, um ser ambíguo, que não só pode tanto uma coisa quanto o seu
         contrário, mas também contém em si uma resistência íntima e irredutível.</p>
    </div>
  </div>
</body>

```