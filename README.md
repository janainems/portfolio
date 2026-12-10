# Portfólio Profissional | Janaine Meira, PMP®

Portfólio online desenvolvido em página única (single-page) com estética de **Atlas Arquitetônico / Blueprint**, reunindo minha trajetória em Gestão de Projetos, Portfólio (PMO), Governança, Dados e Inteligência Artificial.

**Acesso ao portfólio:** `https://janainems.github.io` *(após ativar o GitHub Pages)*

---

## Sobre o Projeto

Este portfólio foi estruturado para apresentar experiências, projetos de alta complexidade, certificações e liderança comunitária de forma clara, interativa e acessível, sem depender de frameworks pesados ou etapas de build. Todo o site roda a partir de um único arquivo HTML com modo claro como padrão e opção de alternância para modo escuro.

### Principais Recursos

* **Radar Interativo de Competências (SVG):** gráfico clicável no topo da página com evidências práticas em 5 frentes (PMO & Portfólio, IA & PD&I, BI & Dados, Produto PSPO e Governança).
* **Busca Rápida (`Ctrl + K` / `⌘ + K`):** paleta de comandos na barra fixa para pesquisar projetos, empresas, ferramentas ou certificações instantaneamente.
* **Mapa de Metrô de Carreira (2007 a 2026):** linha do tempo interativa em estações clicáveis (`E01` a `E06`), com opção para expandir toda a trajetória profissional de uma só vez.
* **Pranchas de Projetos com Filtros e Modal:** cases filtráveis por categoria (PMO & IA, Setor Público, Dados & Inovação, IA Generativa e Voluntariado), detalhados no formato Desafio, Atuação e Resultado.
* **Passaporte Embaixadora Estudantil do Google 2026:** seção dedicada às conquistas da jornada (nível Catalisadora, 1.235 pontos, encontro presencial em São Paulo e entregas práticas com Gemini), acompanhada de nota de transparência sobre atuação voluntária.
* **Acervo de Credenciais e Insights:** filtros por categoria (Certificações, Formação e Google Gemini 2026) e vitrine de publicações no LinkedIn.
* **SEO e Semântica:** estrutura com tags HTML5 semânticas (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`), meta tags Open Graph e dados estruturados em JSON-LD (`Schema.org/Person`).

---

## Tecnologias Utilizadas

* **HTML5** (semântico e acessível)
* **Tailwind CSS** (via CDN, com suporte a modo claro padrão e modo escuro opcional)
* **JavaScript (Vanilla JS)** para filtros dinâmicos, busca rápida, modais, mapa de carreira e cópia de e-mail
* **Google Fonts:** *Space Grotesk*, *Newsreader* e *IBM Plex Mono*

---

## Estrutura do Repositório

```text
.
├── index.html      # Código completo do portfólio (HTML, CSS e JS em arquivo único)
└── README.md       # Documentação do projeto
```

---

## Como Publicar no GitHub Pages

1. Renomeie o arquivo do portfólio (`portfolio_janaine_meira_blueprint.html`) para **`index.html`**.
2. Crie um repositório público no GitHub chamado **`janainems.github.io`** (ou use um repositório de projeto com o nome que preferir).
3. Faça o upload dos arquivos `index.html` e `README.md` para a branch `main`.
4. No repositório, acesse **Settings > Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`, e clique em **Save**.
6. Em alguns instantes, o portfólio estará publicado em `https://janainems.github.io`.

---

## Como Personalizar

* **Foto de perfil:** substitua a URL do atributo `src` na tag `<img>` da seção `#sobre` pelo caminho da sua foto (por exemplo, `./assets/foto-perfil.jpg`).
* **Projetos, Estações e Credenciais:** todo o conteúdo fica centralizado nos arrays `RADAR_DATA`, `STATIONS`, `PROJECTS` e `CREDENTIALS` dentro da tag `<script>` no final do `index.html`, facilitando atualizações rápidas.

---

## Nota de Transparência

A participação no **Programa Embaixadores Estudantis do Google 2026** (realizado pelo Google em parceria com o Amplifica) é registrada neste portfólio de forma transparente como **atuação voluntária e educacional**, sem vínculo empregatício com o Google ou com o Amplifica.

---

## Contato

* **LinkedIn:** [linkedin.com/in/jana-meira](https://www.linkedin.com/in/jana-meira/)
* **GitHub:** [github.com/janainems](https://github.com/janainems)
* **E-mail:** janaine.meira@gmail.com
* **Localização:** Brasília-DF, Brasil
