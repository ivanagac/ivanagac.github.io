# ivanagac.github.io

Site pessoal publicado em <https://ivanagac.github.io>.

## Como publicar um artigo novo

1. Crie um arquivo dentro da pasta `_posts` com o nome no formato
   `ANO-MES-DIA-titulo-do-artigo.md` (por exemplo, `2026-12-15-meu-novo-texto.md`).
2. Comece o arquivo com este cabeçalho:

   ```
   ---
   layout: post
   title: "Título do artigo"
   ---
   ```

3. Escreva o texto logo abaixo, em Markdown.
4. Salve (commit). Em alguns minutos o artigo aparece na página inicial.

## Onde mudar as coisas

- **Nome, descrição e frase de apresentação da página inicial:** arquivo `_config.yml`.
- **Artigos:** pasta `_posts`.
- **Página Sobre mim:** arquivo `sobre.md`.
- **Cores e fontes:** arquivo `assets/css/estilo.css` (as cores ficam no começo do arquivo).
- **Estrutura das páginas (topo, rodapé, lista de artigos):** pasta `_layouts`.
