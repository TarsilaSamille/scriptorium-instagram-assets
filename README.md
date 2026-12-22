# scriptorium-instagram-assets

Mídias públicas dos posts do Instagram do Scriptorium.

A Graph API do Instagram só publica a partir de uma URL pública. Este repositório é público e fica publicado no GitHub Pages, então cada arquivo da pasta `assets/` ganha um endereço assim:

```
https://tarsilasamille.github.io/scriptorium-instagram-assets/assets/NOME-DO-ARQUIVO
```

O agendador fica no repositório privado `scriptorium-instagram`, que usa essa URL como `MEDIA_BASE_URL`.

## Como usar

1. Coloque a imagem ou o vídeo em `assets/` (ex.: `assets/2027-01-05-versiculo.jpg`) e faça o commit na `main`.
2. Espere o GitHub Pages atualizar (normalmente 1 ou 2 minutos) e confira se o endereço abre no navegador.
3. No `data/posts.json` do `scriptorium-instagram`, use no post:
   - `"media_path": "data/assets/2027-01-05-versiculo.jpg"` (o agendador troca `data/assets/` pelo endereço acima), ou
   - `"media_url"` com o endereço completo.

Dicas:

- Use nomes sem espaços nem acentos.
- Imagens: JPEG. Vídeos (reels e itens de carrossel): MP4.
- Tudo aqui é público. Só suba mídia que já pode ser vista por qualquer pessoa.
- O arquivo precisa continuar aqui até o post ser publicado.
