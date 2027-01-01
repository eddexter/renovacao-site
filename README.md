# Renovação FA: site

Site estático do Renovação FA, grupo de futebol.

**No ar:** <https://eddexter.github.io/renovacao-site/>. Cada merge na `main` publica o site.

## Rodar localmente

Requer o [Hugo](https://gohugo.io/) 0.170.1.

```bash
hugo server
```

## Onde editar

| O que | Onde |
|---|---|
| Textos das páginas | `content/` |
| Frase inicial, agenda e Instagram | `hugo.toml` |
| Layout e cores | `layouts/` e `assets/css/site.css` |
| Fotos | `content/galeria/` |
| Página de estatísticas | `layouts/estatisticas/` e `layouts/_partials/estatisticas/` |
| Texto enquanto não há estatísticas | `content/estatisticas/_index.md` |

## Estatísticas

A página é montada no build a partir de arquivos JSON: `temporadas.json` lista os anos e `temporada-AAAA.json` traz os rankings e os placares de cada um.

- `data/exemplo/`: dados **fictícios**. Aparecem no `hugo server` e na verificação dos pull requests, nunca no site publicado.
- `data/publicado/`: dados reais, fora do Git. O workflow `Publicar` os busca a cada publicação. Sem nenhuma temporada, o site mostra o texto "Em breve".

Para ver no computador a versão sem dados fictícios: `hugo server --environment production`.

Quando há resultado novo, o `Publicar` é acionado automaticamente. Se ele falhar, o site anterior continua no ar e uma issue avisa o mantenedor.

## Fotos

O repositório é público e o histórico guarda o arquivo original. Antes do commit:

1. confirme a autorização de quem aparece, com atenção a crianças;
2. reduza a imagem e remova os metadados (EXIF e localização).

As fotos aparecem na ordem do nome do arquivo (`01-`, `02-`...). Descreva cada uma no `content/galeria/index.md`, pois a descrição vira a legenda e o texto alternativo:

```yaml
resources:
  - src: nome-do-arquivo.jpg
    title: Descrição da foto
```

## Como contribuir

- `main` é a branch principal e `develop` a de desenvolvimento.
- Crie `feature/*` a partir de `develop` e volte por pull request.
- Não inclua segredos, e-mails pessoais nem dados de atletas.

## Créditos

Fonte Bebas Neue, sob a licença em `static/fonts/LICENSE-BebasNeue.txt`.
