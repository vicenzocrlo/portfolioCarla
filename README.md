# Site profissional – Carla Cirilo

Site institucional em React, publicado na Vercel. Todo o conteúdo fica em um único arquivo de dados, e os componentes cuidam só da apresentação: para mudar um texto ou criar uma página, não é preciso mexer em componente nenhum.

**No ar:** https://portfolio-carla-ecru.vercel.app/

## Destaques técnicos

- **React 18 + Vite**, sem outras dependências
- **Conteúdo separado da apresentação:** textos, páginas, menu, links e contatos ficam em `src/data/conteudo.js`
- **Páginas montadas por blocos:** `Page` monta cada página a partir de uma lista de blocos, e `Blocks` renderiza cada tipo (título, parágrafo, citação, lista, imagem, cards e botão)
- **Animação de abertura** com assinatura em SVG (`Intro`)
- **Publicado na Vercel**, com build de produção gerado pelo Vite

## Estrutura

```
src/
├── data/conteudo.js      # todo o conteúdo do site
├── components/
│   ├── Intro.jsx         # assinatura animada de abertura
│   ├── Header.jsx        # menu
│   ├── Page.jsx          # montagem de cada página
│   └── Blocks.jsx        # tipos de bloco
└── styles/style.css      # cores, fontes e visual
public/img/               # imagens
```

## Como rodar

Precisa do Node.js (versão LTS).

```bash
npm install
npm run dev
```

Abra o endereço que aparecer no terminal (normalmente http://localhost:5173). Para gerar a versão de produção: `npm run build`.

## Como adicionar uma página

Copie um item de `PAGINAS` em `src/data/conteudo.js` e troque o `id` e o `menu`.

---

Desenvolvido por [Vicenzo Cirilo](https://www.linkedin.com/in/vicenzo-cirilo/)
