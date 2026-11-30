# Primeiros passos com JavaScript: manipulando elementos HTML

## 1. O que vem depois do CSS?

Até aqui, usamos HTML para estruturar páginas e CSS para definir sua
aparência. Com JavaScript, vamos adicionar comportamento e interação.

Uma boa primeira etapa não é começar por frameworks, orientação a
objetos ou sintaxe avançada. É aprender a selecionar elementos HTML, ler
e alterar suas informações e reagir às ações de quem usa a página.

Ao final deste tutorial, você vai criar uma página que responde a um
clique, altera um texto, muda uma classe CSS e lê o conteúdo de um
campo.

## 2. O que é um objeto HTML?

Quando o navegador carrega um documento HTML, ele interpreta as tags e
constrói uma representação organizada da página, chamada **DOM**
(*Document Object Model*).

Pense no DOM como uma árvore de elementos. Cada tag HTML vira um objeto
que o JavaScript consegue acessar e manipular.

Por exemplo:

``` html
<h1 id="titulo">Minha página</h1>
<input id="nome" type="text" value="Ana">
<button id="botao">Clique aqui</button>
```

O navegador cria objetos que representam o `h1`, o `input` e o `button`.
Esses objetos possuem:

-   **Propriedades:** informações que podemos consultar ou alterar, como
    texto, valor, classes e estilos.
-   **Métodos:** ações que o objeto sabe executar, como adicionar uma
    classe ou remover um elemento.
-   **Eventos:** acontecimentos aos quais podemos responder, como um
    clique, uma digitação ou o envio de um formulário.

É importante entender que não estamos alterando o arquivo HTML original.
Estamos alterando a página que está carregada no navegador, por meio dos
objetos do DOM.

## 3. Como selecionar um elemento?

Antes de modificar um elemento, precisamos encontrá-lo. O JavaScript
oferece diferentes métodos para isso.

### `document.querySelector()`

O `querySelector()` procura e retorna o **primeiro elemento** que
corresponde a um seletor CSS.

``` javascript
const titulo = document.querySelector("#titulo");
const primeiroParagrafo = document.querySelector("p");
const destaque = document.querySelector(".destaque");
```

Observe que usamos os mesmos seletores do CSS:

-   `"#titulo"` seleciona o elemento com `id="titulo"`.
-   `".destaque"` seleciona o primeiro elemento com `class="destaque"`.
-   `"p"` seleciona o primeiro parágrafo.

O nome correto é `querySelector`, não `getElementByQuery`.

### `document.querySelectorAll()`

Quando queremos selecionar **todos** os elementos que correspondem a um
seletor, usamos `querySelectorAll()`.

``` javascript
const paragrafos = document.querySelectorAll("p");

paragrafos.forEach((paragrafo) => {
    console.log(paragrafo.textContent);
});
```

O resultado é uma coleção de elementos. Podemos percorrê-la com
`forEach()`.

### Outros métodos de seleção

Existem outras formas de localizar elementos:

``` javascript
document.getElementById("titulo");
document.getElementsByClassName("destaque");
document.getElementsByTagName("p");
```

Resumo:

  -----------------------------------------------------------------------
  Método                              O que retorna
  ----------------------------------- -----------------------------------
  `querySelector()`                   O primeiro elemento que corresponde
                                      ao seletor

  `querySelectorAll()`                Todos os elementos que correspondem
                                      ao seletor

  `getElementById()`                  O elemento com o ID informado

  `getElementsByClassName()`          Uma coleção de elementos com a
                                      classe informada

  `getElementsByTagName()`            Uma coleção de elementos com a tag
                                      informada
  -----------------------------------------------------------------------

Nesta UC, vamos usar bastante `querySelector()` e
`querySelectorAll()`, porque aceitam seletores CSS e são bastante
versáteis.

Se nenhum elemento for encontrado, `querySelector()` retorna `null`. Por
isso, o seletor precisa corresponder a algo que exista no HTML.

## 4. Quais propriedades podemos alterar?

Depois de selecionar um elemento, podemos acessar suas propriedades.

Considere este HTML:

``` html
<h1 id="titulo">Olá, mundo!</h1>
<input id="campo" type="text" value="Texto inicial">
<img id="imagem" src="foto.jpg" alt="Uma paisagem">
```

### Texto: `textContent`

Lê ou altera o texto de um elemento.

``` javascript
const titulo = document.querySelector("#titulo");

console.log(titulo.textContent);

titulo.textContent = "Meu primeiro código JavaScript";
```

`textContent` trata o conteúdo como texto. Se você atribuir uma string
com tags HTML, elas aparecerão como texto, e não serão interpretadas
como elementos.

### HTML interno: `innerHTML`

Permite ler ou alterar o conteúdo HTML que existe dentro de um elemento.

``` javascript
titulo.innerHTML = "Olá, <strong>turma</strong>!";
```

Nesse caso, a palavra `turma` será exibida em negrito.

**Atenção:** não use `innerHTML` para inserir diretamente conteúdo
recebido de usuários ou de fontes não confiáveis. Isso pode abrir
brechas de segurança. Para inserir texto comum, prefira `textContent`.

### Campos de formulário: `value`

Em campos como `input`, `textarea` e `select`, a propriedade `value`
representa o valor atual.

``` javascript
const campo = document.querySelector("#campo");

console.log(campo.value);

campo.value = "Novo conteúdo";
```

### Imagens e links: `src` e `href`

Algumas propriedades correspondem a atributos conhecidos do HTML.

``` javascript
const imagem = document.querySelector("#imagem");

imagem.src = "outra-foto.jpg";
imagem.alt = "Descrição da nova imagem";
```

Para um link:

``` javascript
const link = document.querySelector("a");

link.href = "https://www.google.com";
link.textContent = "Acessar o Google";
```

### Classes CSS: `classList`

Podemos adicionar, remover ou alternar classes de um elemento. Essa é
uma das formas mais úteis de integrar JavaScript e CSS.

``` javascript
const titulo = document.querySelector("#titulo");

titulo.classList.add("destaque");
titulo.classList.remove("destaque");
titulo.classList.toggle("destaque");
```

-   `add()` adiciona uma classe.
-   `remove()` remove uma classe.
-   `toggle()` adiciona a classe se ela não existir ou remove se ela já
    existir.
-   `contains()` verifica se a classe está presente.

``` javascript
if (titulo.classList.contains("destaque")) {
    console.log("O título está destacado.");
}
```

### Estilos diretamente: `style`

Também é possível alterar CSS diretamente pelo JavaScript:

``` javascript
titulo.style.color = "blue";
titulo.style.backgroundColor = "lightgray";
titulo.style.fontSize = "32px";
```

Observe que propriedades CSS com hífen passam a usar camelCase no
JavaScript: `background-color` vira `backgroundColor`.

Apesar de funcionar, prefira criar classes no CSS e ativá-las com
`classList`. Assim, a aparência continua organizada no arquivo CSS.

### Propriedades booleanas: `checked` e `disabled`

Alguns elementos possuem propriedades que representam estados
verdadeiros ou falsos.

``` html
<input id="aceito" type="checkbox">
<button id="enviar">Enviar</button>
```

``` javascript
const checkbox = document.querySelector("#aceito");
const botao = document.querySelector("#enviar");

console.log(checkbox.checked);

botao.disabled = true;
```

`checked` informa se uma caixa de seleção está marcada. `disabled`
define se um controle está desabilitado.

## 5. Como fazer o JavaScript reagir a uma ação?

Até agora, executamos comandos diretamente. Mas páginas interativas
precisam reagir ao que a pessoa faz. Para isso, usamos **eventos**.

Um evento é algo que acontece na página: um clique, uma digitação, uma
mudança de opção, o envio de um formulário etc.

### O evento `click`

HTML:

``` html
<button id="botao">Clique aqui</button>
<p id="mensagem">Aguardando...</p>
```

JavaScript:

``` javascript
const botao = document.querySelector("#botao");
const mensagem = document.querySelector("#mensagem");

botao.addEventListener("click", function () {
    mensagem.textContent = "Você clicou no botão!";
});
```

O `addEventListener()` registra uma função para ser executada quando
determinado evento acontecer.

No exemplo, a função só será executada quando o botão receber um clique.

Também podemos escrever a função com arrow function:

``` javascript
botao.addEventListener("click", () => {
    mensagem.textContent = "Você clicou no botão!";
});
```

### Outros eventos comuns

  Evento        Quando acontece
  ------------- ---------------------------------------------------------
  `click`       Quando o elemento é clicado
  `input`       Quando o valor de um campo está sendo alterado
  `change`      Quando uma alteração é confirmada, como mudar uma opção
  `submit`      Quando um formulário é enviado
  `mouseover`   Quando o ponteiro do mouse entra no elemento
  `keydown`     Quando uma tecla é pressionada

Exemplo com `input`:

``` html
<input id="nome" type="text" placeholder="Digite seu nome">
<p id="resultado"></p>
```

``` javascript
const campoNome = document.querySelector("#nome");
const resultado = document.querySelector("#resultado");

campoNome.addEventListener("input", () => {
    resultado.textContent = `Olá, ${campoNome.value}!`;
});
```

A cada alteração no campo, o texto é atualizado.

## 6. Montando uma pequena interação

Agora vamos juntar os conceitos em um exemplo completo.

O objetivo é criar um botão que altera o tema de um cartão. A aparência
ficará no CSS e o JavaScript será responsável por alternar uma classe.

### Estrutura de arquivos

``` text
projeto/
├── index.html
├── style.css
└── script.js
```

### `index.html`

``` html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Primeiro projeto com JavaScript</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js" defer></script>
</head>
<body>
    <main class="cartao" id="cartao">
        <h1 id="titulo">Olá, estudante!</h1>
        <p id="descricao">Este é nosso primeiro projeto interativo.</p>
        <button id="botaoTema">Alterar tema</button>
    </main>
</body>
</html>
```

O atributo `defer` faz com que o navegador carregue o arquivo JavaScript
sem bloquear a leitura do HTML e execute o script depois que o documento
tiver sido interpretado. É uma forma prática de evitar que o JavaScript
tente selecionar elementos antes de eles existirem.

### `style.css`

``` css
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
    min-height: 100vh;
    display: grid;
    place-items: center;
    margin: 0;
}

.cartao {
    background-color: white;
    color: #222;
    padding: 32px;
    border-radius: 12px;
    width: min(90%, 400px);
    text-align: center;
    box-shadow: 0 4px 16px #0002;
}

.cartao.escuro {
    background-color: #222;
    color: white;
}

button {
    padding: 10px 16px;
    border: 0;
    border-radius: 6px;
    cursor: pointer;
}
```

### `script.js`

``` javascript
const cartao = document.querySelector("#cartao");
const botaoTema = document.querySelector("#botaoTema");

botaoTema.addEventListener("click", () => {
    cartao.classList.toggle("escuro");
});
```

Observe o que acontece:

1.  O JavaScript seleciona o cartão e o botão.
2.  O botão recebe um evento de clique.
3.  Quando clicamos, `classList.toggle()` alterna a classe `escuro`.
4.  O CSS define a aparência do cartão quando essa classe está presente.

O JavaScript não precisa conhecer todas as cores e propriedades visuais.
Ele apenas muda o estado do elemento, e o CSS cuida da apresentação.

## 7. Atividade prática

Crie uma página de perfil pessoal com HTML e CSS. Depois, utilize
JavaScript para adicionar interatividade.

A página deve conter:

-   Um título com seu nome.
-   Uma imagem ou avatar.
-   Um pequeno texto de apresentação.
-   Um campo para digitar uma nova apresentação.
-   Um botão para atualizar o texto.
-   Um botão para alternar entre tema claro e escuro.

### Requisitos

1.  Selecione os elementos usando `document.querySelector()`.
2.  Ao clicar no botão de atualização, substitua o texto de apresentação
    pelo conteúdo digitado no campo.
3.  Ao clicar no botão de tema, alterne uma classe CSS no elemento
    principal.
4.  Se o campo estiver vazio, não atualize a apresentação.
5.  Organize o projeto em três arquivos: HTML, CSS e JavaScript.

### Desafio extra

Adicione um botão para aumentar o tamanho da fonte do texto de
apresentação e outro para diminuí-lo.

Pense: qual propriedade você precisaria alterar? Como poderia guardar o
tamanho atual da fonte?

## 8. O que aprendemos?

Neste primeiro contato, trabalhamos com os fundamentos da manipulação do
DOM:

-   O navegador transforma o HTML em uma estrutura de objetos chamada
    DOM.
-   O JavaScript seleciona elementos para poder interagir com eles.
-   Propriedades como `textContent`, `value`, `src` e `checked` permitem
    consultar e alterar informações.
-   `classList` conecta o JavaScript às classes definidas no CSS.
-   `addEventListener()` permite responder a eventos.
-   HTML, CSS e JavaScript têm responsabilidades diferentes, mas
    trabalham juntos.

**Próximo passo:** depois de dominar seleção, propriedades e eventos,
podemos avançar para variáveis, condicionais e funções aplicadas a
pequenas funcionalidades, como validação de formulários, contadores e
listas de tarefas.
