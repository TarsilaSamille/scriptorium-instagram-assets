# scriptorium-instagram-assets

Mídias públicas dos posts do Instagram do Scriptorium.

A Graph API do Instagram só publica a partir de uma URL pública. Como este repositório é público, cada arquivo da pasta `assets/` ganha um endereço assim:

```
https://raw.githubusercontent.com/tarsilasamille/scriptorium-instagram-assets/main/assets/NOME-DO-ARQUIVO
```

Esse endereço serve imagens com o tipo certo, mas entrega vídeos como arquivo genérico, e a Meta pode recusar. Para vídeos, o melhor é ligar o GitHub Pages (Settings > Pages > Deploy from a branch > `main`, pasta `/`). Aí o endereço passa a ser:

```
https://tarsilasamille.github.io/scriptorium-instagram-assets/assets/NOME-DO-ARQUIVO
```

e a variável `MEDIA_BASE_URL` do `scriptorium-instagram` deve apontar para `https://tarsilasamille.github.io/scriptorium-instagram-assets/assets`.

O agendador fica no repositório privado `scriptorium-instagram`, que usa essa URL como `MEDIA_BASE_URL`.

## Como usar

1. Coloque a imagem ou o vídeo em `assets/` (ex.: `assets/2027-01-05-versiculo.jpg`) e faça o commit na `main`.
2. Confira se o endereço abre no navegador (com o GitHub Pages, ele leva 1 ou 2 minutos para atualizar).
3. No `data/posts.json` do `scriptorium-instagram`, use no post:
   - `"media_path": "data/assets/2027-01-05-versiculo.jpg"` (o agendador troca `data/assets/` pelo endereço acima), ou
   - `"media_url"` com o endereço completo.

Dicas:

- Use nomes sem espaços nem acentos.
- Imagens: JPEG. Vídeos (reels e itens de carrossel): MP4.
- Tudo aqui é público. Só suba mídia que já pode ser vista por qualquer pessoa.
- O arquivo precisa continuar aqui até o post ser publicado.
