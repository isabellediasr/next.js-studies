# 📘 Next.js

## 🔗 Links
- ❗ Documentação oficial: https://nextjs.org/docs
- ❗ Roadmap base: https://roadmap.sh/nextjs

## 📑 Sumário
  - [📌 O que é Next.js?](#-o-que-é-nextjs)
  - [📌 Porque escolher o Next.js?](#-porque-escolher-o-nextjs)
  - [📌 Estratégias de Renderização](#-estratégias-de-renderização)
    - [Static Site Generation (SSG)](#static-site-generation-ssg)
    - [Server-Side Rendering (SSR)](#server-side-rendering-ssr)
    - [Incremental Static Regeneration (ISR)](#incremental-static-regeneration-isr)
    - [Client Side Rendering (CSR)](#client-side-rendering-csr)

---

## 📌 O que é Next.js?

**Next.js** é um **framework de React** que permite funcionalidades como **Server-Side Rendering (SSR)** e **Static Site Generation (SSG)** para aplicações web. Ele fornece uma estrutura para organizar componentes React, gerenciar o roteamento e otimizar o desempenho. O Next.js simplifica o processo de criação de aplicações web full-stack prontas para produção usando React.

## 📌 Porque escolher o Next.js?

**Next.js** é um **framework de React** que oferece recursos e otimizações extras além do que o React fornece por conta própria. Ao escolher um framework baseado em React, o Next.js se destaca porque simplifica o desenvolvimento com funcionalidades como roteamento integrado, Server-Side Rendering (SSR) e Static Site Generation (SSG). Essas capacidades melhoram o desempenho, o SEO e a experiência geral do desenvolvedor em comparação com a criação de uma aplicação React do zero ou com o uso de outros frameworks que exigem mais configurações manuais.

## 📌 Estratégias de Renderização

### Static Site Generation (SSG)

**Static Site Generation** é quando o HTML é gerado no momento do **build/compilação**. Esse HTML então é usado para cada requisição. **Static Site Generation** é provavelmente o melhor tipo de estratégia de renderização para **SEO (Search Engine Optimization)**, pois não só você tem todo o HTML carregado na página porque ele é pré-renderizado, mas também ajuda no desempenho da página – agora outro fator de classificação quando se trata de SEO.

### Server-Side Rendering (SSR)

Assim como o **SSG**, **Server-Side Rendering** é pré-renderizada, o que também a torna excelente para SEO. Em vez de ser **gerado no momento da compilação**, como no **SSG**, o HTML do **SSR** é **gerado no momento da solicitação**. Isso é ótimo para quando você tem páginas muito dinâmicas.

> #### SSG x SSR
> **SSG ➜** Usado quando o conteúdo não muda com frequência.  
> O HTML é gerado no build e reutilizado em todas as requisições.
>
> **SSR ➜** Usado quando o conteúdo precisa estar sempre atualizado.  
> O HTML é gerado a cada requisição no servidor.


### Incremental Static Regeneration (ISR)

Se você tiver uma quantidade muito grande de páginas, gerar todas no momento da build/compilação pode não ser viável. O Next.js permite criar ou atualizar páginas estáticas depois de compilar seu site.

O **Incremental Static Regeneration** permite que desenvolvedores e editores de conteúdo usem a geração estática por página, sem precisar recompilar o site inteiro. Com a **ISR**, você pode manter os benefícios do estático enquanto escala para milhões de páginas.

### Client Side Rendering (CSR)

Renderização do lado do cliente (CSR)
O **Client-Side Rendering** permite que os desenvolvedores tornem seus sites totalmente renderizados no navegador a partir do **JavaScript**. No carregamento inicial da página, um único arquivo HTML é geralmente servido com pouco ou nenhum conteúdo até que você busque o JavaScript e o navegador compile tudo.

Como comentamos acima, em geral, a renderização do lado do cliente não é recomendada para um SEO ideal.

A CSR é perfeita para painéis com muitos dados, páginas de contas ou qualquer página que você não precise que esteja em nenhum índice de mecanismo de pesquisa.

### Resumo

O mais importante para o SEO é que os dados e metadados da página estejam disponíveis no carregamento da página sem JavaScript. Nesse caso, SSG ou SSR serão suas melhores opções.

Um dos principais pontos fortes do Next.js é que cada um dos métodos de renderização acima pode ser feito por página. Você pode querer que as postagens do seu blog sejam geradas estaticamente, que o painel da conta dos seus clientes seja renderizado no lado do cliente e, talvez, que você tenha um feed de notícias que deseja renderizar no lado do servidor.