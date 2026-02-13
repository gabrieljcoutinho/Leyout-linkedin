# LinkedIn Profile Mockup - HTML & CSS

Este projeto é um modelo (mockup) de perfil profissional inspirado na interface do LinkedIn. Ele foi desenvolvido utilizando **HTML5** semântico e **CSS3** moderno (Grid e Flexbox) para criar uma página de portfólio pessoal elegante, responsiva e de alta legibilidade.

---

## Características do Projeto

O layout foi projetado para destacar informações profissionais de forma organizada e visualmente atraente:

### 1. Arquitetura de Layout
* **Grid System**: Utiliza `display: grid` para separar o conteúdo em duas colunas principais (Sidebar e Feed de Conteúdo).
* **Responsividade**: Possui Media Queries para adaptar o layout em dispositivos móveis, transformando a grade de duas colunas em uma única coluna vertical.
* **Design System**: Uso de variáveis CSS (`:root`) para gerenciar cores, bordas e sombras, facilitando a manutenção e personalização do tema.

### 2. Componentes da Sidebar (Esquerda)
* **Cartão de Identificação**: Foto de perfil com proporção 1:1, nome, cargo atual e localização.
* **Call to Action (CTA)**: Botões de "Conectar" e "Mensagem" com efeitos de transição.
* **Seção de Contato**: Links diretos para e-mail, GitHub e portfólio.
* **Hard Skills**: Tags (pills) para visualização rápida de competências.

### 3. Conteúdo Principal (Direita)
* **Headline**: Um banner de destaque para a proposta de valor do profissional.
* **Resumo Profissional**: Espaço dedicado para a "Bio" ou seção "Sobre".
* **Timeline de Experiência**: Lista detalhada de cargos, datas e conquistas.
* **Barras de Progresso**: Indicadores visuais de nível de proficiência em tecnologias específicas (React, JS, HTML/CSS).

---

## Tecnologias Utilizadas

* **HTML5**: Estrutura acessível com uso de tags como `<main>`, `<aside>`, `<section>` e `<article>`.
* **CSS3**: 
  - **Flexbox**: Para alinhamento de itens internos e botões.
  - **CSS Grid**: Para o esqueleto principal da página.
  - **Gradientes e Sombras**: Para profundidade e acabamento moderno.
* **Google Fonts (Inter)**: Tipografia otimizada para leitura em telas.

---

## Como Personalizar

Para adaptar este modelo ao seu perfil, basta alterar os seguintes campos no HTML:
1.  **Imagens**: Substitua o `src` da tag `<img>` pela URL da sua foto.
2.  **Cores**: Altere as variáveis no topo do CSS (`--accent`, `--bg`, etc.) para as cores da sua marca pessoal.
3.  **Habilidades**: Ajuste a largura das barras de progresso alterando o `style="width: XX%"` nas tags `<i>` dentro da seção de habilidades.

---

## Visualização

O projeto foca em uma experiência de usuário (UX) limpa, com estados de `hover` suaves em todos os cartões interativos, simulando a sensação de uma aplicação web real.

---
Desenvolvido como um modelo de portfólio estático de alta performance.
