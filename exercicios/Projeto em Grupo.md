# Trabalho: Redesign do Portal Senac-RS

## Proposta

O desafio consiste em desenvolver uma nova versão do site do **Senac-RS**, utilizando HTML, CSS e JavaScript.

A proposta é recriar as principais interfaces do portal institucional, utilizando o site original como referência, mas buscando propor uma experiência melhor para o usuário.

O objetivo não é simplesmente copiar o site existente, mas repensar sua organização, navegação e apresentação das informações, priorizando:

- Melhor usabilidade e facilidade de navegação.
- Organização clara e intuitiva das informações.
- Identidade visual consistente.
- Interfaces modernas e responsivas.
- Facilidade para encontrar cursos, unidades e informações institucionais.

Os alunos têm liberdade para propor melhorias visuais e funcionais, desde que mantenham a identidade institucional do Senac-RS.

O projeto deverá ser desenvolvido exclusivamente no front-end, sem necessidade de backend ou banco de dados.

O trabalho pode ser realizado individualmente ou em grupos de até 3 integrantes.

**Site de referência:** https://www.senacrs.com.br/

## Interfaces obrigatórias

O projeto deverá contemplar as seguintes páginas:

### 1. Página inicial

- Cabeçalho com logotipo e menu de navegação.
- Banner ou destaque principal.
- Seção de cursos em destaque.
- Seção de notícias ou eventos.
- Rodapé com informações institucionais.

### 2. Página de cursos

- Catálogo de cursos.
- Cards com informações dos cursos.
- Pesquisa de cursos por nome.
- Filtros por categoria.
- Página ou seção com detalhes de um curso.

### 3. Página de unidades

- Listagem de unidades do Senac-RS.
- Pesquisa de unidades por cidade.
- Informações de contato.
- Endereço e horário de funcionamento.

### 4. Página de contato

- Formulário de contato.
- Validação dos campos utilizando JavaScript.
- Mensagens de erro e confirmação.
- Informações institucionais.

## Requisitos técnicos

### HTML

- Utilizar HTML semântico.
- Organizar adequadamente a estrutura das páginas.
- Utilizar elementos apropriados para cada tipo de conteúdo.

### CSS

O projeto deverá utilizar CSS modular, separando os estilos em diferentes arquivos.

A organização deverá seguir esta estrutura:

```text
projeto/
│
├── index.html
│
├── paginas/
│   ├── cursos.html
│   ├── unidades.html
│   └── contato.html
│
├── css/
│   ├── main.css
│   ├── base.css
│   ├── layout.css
│   └── components/
│       ├── header.css
│       ├── footer.css
│       ├── cards.css
│       └── forms.css
│
├── script/
│   └── script.js
│
└── assets/
    ├── images/
    └── icons/
