# O Grande Catálogo

Catálogo interativo dos álbuns mais bem avaliados da história da música — com filtros por gênero, década, nota e formato, painel de estatísticas e busca de capas reais.

## Rodando localmente

O site precisa ser servido por HTTP (abrir o arquivo direto com `file://` não funciona, porque o runtime faz um `fetch` da própria página).

```bash
python3 -m http.server 8000
```

Depois abra <http://localhost:8000>.

## Arquivos

- `index.html` — página e lógica do catálogo
- `albums.js` — os dados (`window.ALBUMS`)
- `support.js` — runtime que renderiza o template

## Capas

As capas vêm da iTunes Search API, que é pública e não pede chave, mas limita a ~20 chamadas por minuto por IP. Por isso as capas são buscadas só para os álbuns visíveis na página atual, em fila, e ficam guardadas em `localStorage` entre visitas. Em navegação rápida por muitas páginas, algumas capas podem demorar a aparecer na primeira passada.
