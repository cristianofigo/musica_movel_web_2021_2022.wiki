Algumas especificações específicas para rodar sketchs em dispositivos móveis, onde alguns gestos do mouse podem ser interpretados como voltar a página anterior ou recarregar a página.

``` javascript
// Adicione essa função para bloquear o deslizamento em dispositivos móveis
function touchMoved() {
  // faça algo
  return false;
}
```

Para usar a largura e altura da tela do dispositivo deve-se definir o canvas com as variáveis de sistema como por exemplo:

``` javascript
function setup() {
createCanvas(windowWidth, windowHeight);
}
```