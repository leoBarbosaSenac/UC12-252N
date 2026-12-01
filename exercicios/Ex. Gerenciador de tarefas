# Atividade: Gerenciador de Tarefas

## Objetivo

Desenvolver uma aplicação web simples para gerenciamento de tarefas,
utilizando **HTML, CSS e JavaScript**.

A aplicação deverá permitir adicionar novas tarefas e excluir tarefas
específicas, praticando a manipulação dinâmica do DOM.

## 1. Estrutura da aplicação

A página deverá conter:

-   Um título com o nome da aplicação.
-   Um campo de texto para digitar uma nova tarefa.
-   Um botão para adicionar a tarefa.
-   Uma área onde serão exibidas as tarefas cadastradas.

Cada tarefa deverá ser apresentada em um **card individual**.
## 2. Adicionando tarefas

Quando o usuário digitar uma tarefa e clicar no botão de adicionar, o
JavaScript deverá:

1.  Capturar o texto digitado no campo.
2.  Verificar se o campo não está vazio.
3.  Criar um novo card para representar a tarefa.
4.  Inserir o texto da tarefa dentro do card.
5.  Adicionar o card à área de tarefas.
6.  Limpar o campo de texto.

## 3. Excluindo tarefas

Cada card deverá possuir um botão de excluir.

Ao clicar nesse botão, somente o card correspondente deverá ser removido
da página.

## 4. Dicas de JavaScript

Para desenvolver a aplicação, você poderá utilizar os seguintes
recursos:

### Selecionando elementos

``` javascript
document.querySelector()
```

Permite selecionar elementos HTML para manipulá-los através do
JavaScript.

### Criando elementos

``` javascript
document.createElement()
```

Permite criar novos elementos HTML dinamicamente.

Exemplo:

``` javascript
const novoCard = document.createElement("div");
```

Nesse exemplo, criamos um novo elemento `div` que poderá representar um
card de tarefa.

### Inserindo conteúdo

``` javascript
elemento.textContent = "Minha tarefa";
```

Permite definir o texto que será exibido dentro de um elemento HTML.

### Adicionando elementos à página

``` javascript
elementoPai.appendChild(novoElemento);
```

Adiciona um elemento dentro de outro elemento que já existe na página.

Exemplo:

``` javascript
listaTarefas.appendChild(novoCard);
```

Nesse caso, o card será inserido dentro do elemento que representa a
área de tarefas.

### Removendo elementos

``` javascript
elemento.remove();
```

Remove um elemento HTML da página.

Pode ser utilizado para excluir o card correspondente quando o usuário
clicar no botão de excluir.

### Detectando eventos

``` javascript
botao.addEventListener("click", function() {

});
```

Permite executar uma função quando o usuário clicar em um botão.

## 5. Organização dos arquivos

O projeto deverá ter uma organização modular, separando os arquivos CSS
de acordo com sua responsabilidade.

Utilize a seguinte estrutura:

``` text
gerenciador-tarefas/
│
├── index.html
│
├── css/
│   ├── main.css
│   ├── base.css
│   ├── layout.css
│   │
│   └── components/
│       ├── botoes.css
│       ├── cards.css
│       └── formularios.css
│
└── js/
    └── script.js
```

### Responsabilidade de cada arquivo

-   **main.css:** arquivo principal de CSS. Deve importar os demais
    arquivos da aplicação.
-   **base.css:** configurações gerais, como reset, fonte padrão, cores
    e estilos básicos da página.
-   **layout.css:** organização e posicionamento das grandes áreas da
    página, como o cabeçalho, o conteúdo principal e a área de tarefas.
-   **components/:** pasta destinada aos estilos de componentes
    específicos da interface, como botões, cards e formulários.
-   **script.js:** código JavaScript responsável pelas funcionalidades e
    pela manipulação do DOM.

No arquivo `main.css`, utilize `@import` para importar os outros
arquivos CSS. Por exemplo:

``` css
@import url("./base.css");
@import url("./layout.css");
@import url("./components/botoes.css");
@import url("./components/cards.css");
@import url("./components/formularios.css");
```

Organize os estilos nos arquivos correspondentes, evitando concentrar
todo o CSS em um único arquivo.

Utilize o HTML para estruturar a página, o CSS modular para estilizar e
organizar a interface e o JavaScript para implementar as
funcionalidades.
