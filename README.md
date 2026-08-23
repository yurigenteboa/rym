# O Grande Catálogo

Catálogo interativo dos álbuns mais bem avaliados da história da música — com filtros por gênero, década, nota e formato, painel de estatísticas e capas reais.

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

As capas vêm do [MusicBrainz](https://musicbrainz.org) + [Cover Art Archive](https://coverartarchive.org), em duas etapas:

1. Uma busca no MusicBrainz (`/ws/2/release-group`) resolve o MBID do álbum. Essa é a única etapa limitada: ~1 requisição por segundo por IP, então as buscas vão por fila.
2. Com o MBID, a capa é uma URL direta do Cover Art Archive (`/release-group/<mbid>/front-500`), que não tem rate limit e entra direto na tag `<img>` — sem `fetch`, sem CORS.

Álbuns sem capa no arquivo respondem 404, o `onError` da imagem dispara e o disco volta para o gradiente gerado a partir do nome. Os MBIDs resolvidos ficam em `localStorage`, então cada visitante busca cada álbum só uma vez.

Só são buscados os álbuns visíveis (topo da lista, página atual, modal aberto) — nunca os ~4.000 de uma vez.
