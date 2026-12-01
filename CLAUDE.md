# CLAUDE.md

Este repositório é **público**. Ele é publicado pelo GitHub Pages e só deve conter
a página (`index.html`), as ROMs, os zips para download e os screenshots dos jogos
(`img/`). Não ponha aqui código-fonte dos jogos, caminhos absolutos da máquina local,
dados pessoais nem notas internas. Os caminhos relativos dos repositórios dos jogos
(`../msx/...`, na última seção) são a exceção: fazem parte do roteiro.

## Como funciona

- Site estático no GitHub Pages: branch `main`, pasta `/ (root)`. Cada push publica
  o site de novo (cerca de 1 minuto; aparece na aba *Actions* como
  "pages build and deployment").
- `.nojekyll` (vazio) faz o Pages servir os arquivos como estão. Não remova.
- O repositório precisa continuar público: no plano gratuito, um repositório privado
  perde o Pages e o site sai do ar.
- O WebMSX baixa a ROM por JavaScript no navegador, então o servidor precisa mandar
  `Access-Control-Allow-Origin`. O GitHub Pages manda `*`. Google Drive, Dropbox e
  anexos de *Releases* do GitHub **não** servem (redirecionam, sem CORS). Hospede as
  ROMs aqui mesmo.
- Cache: o Pages manda `Cache-Control: max-age=600`; quem já abriu o jogo pode
  receber a ROM antiga por até 10 minutos. Se for preciso forçar a versão nova para
  todos, use `data-rom="arquivo.rom?v=X.Y.Z"` (o servidor ignora o parâmetro). Por
  enquanto o dono preferiu não usar isso.

## index.html

- Página bilíngue, uma lista `<ul>` com um `<li>` por jogo. O português é sempre o
  do Brasil (`pt-BR`: "tela", não "ecrã"; gerúndio "jogando") e o inglês sempre o
  britânico (`en-GB`: "colour", "-ise", "programme"...). Ao mexer em qualquer texto,
  confira as duas versões nesse sentido.
- Os textos ficam todos no objeto `TEXTOS`, no `<script>` no fim do `index.html`,
  cada chave com `pt` e `en`. No HTML os elementos levam só `data-t="chave"`
  (conteúdo, pode ter HTML) ou `data-t-alt="chave"` (alt de imagem), e ficam vazios.
  O idioma é o escolhido no menu de bandeiras (Brasil / Reino Unido, SVG embutido,
  no canto superior direito; guardado em `localStorage`); senão português se o
  navegador preferir `pt*`, inglês nos outros casos.
- Cada link tem `data-rom` (arquivo, relativo à página) e `data-machine` (máquina do
  WebMSX). Um script monta o `href` a partir de `location.href`, então nenhum domínio
  ou usuário fica fixo no HTML. Mantenha assim.
- Exceção: as meta tags Open Graph no `<head>` (miniatura do link no Facebook,
  WhatsApp etc.) têm a URL absoluta da página e da imagem, porque os robôs das redes
  sociais não executam JavaScript. A imagem é `img/og-terrafnt.png`, 1200×630, feita
  da tela-título do Terra Front ampliada 3× e centralizada no preto do MSX:
  `convert img/terrafnt-titulo.png -filter point -resize 300% -background "srgb(0,4,0)" -gravity center -extent 1200x630 img/og-terrafnt.png`.
  Se `img/terrafnt-titulo.png` mudar, gere-a de novo.
- URL gerada:
  `https://webmsx.org/?M=<máquina>&P=RAMNORMAL,NODISK&ROM=<URL codificada>&ROM_FORMAT=Normal`
  - `M`: `MSX1A` para jogos de MSX1; `MSX2A` (ou `MSX2PA` para MSX2+) para os outros.
  - `P=RAMNORMAL,NODISK`: RAM normal, sem drive de disco.
  - `ROM_FORMAT=Normal`: ROM simples de até 32 KB, sem mapper. Se entrar uma ROM com
    mapper (ASCII8, ASCII16, Konami...), o formato fixo no script precisa virar um
    atributo por jogo (por exemplo `data-format`), com o nome que o WebMSX usa.

- Cada jogo é um `<li class="jogo">` com título, máquina, descrição, dois screenshots
  (`img/<rom>-titulo.png` e `img/<rom>-jogo.png`, 256×192, a área ativa da tela do
  MSX, sem borda), o botão "Jogar" (`<a class="jogar" data-rom=... data-machine=...>`) e, ao lado, o botão
  "Baixar" (`<a class="baixar" href="<zip>" download>`), os dois dentro de `<div class="botoes">`.
  O CSS amplia as imagens com `image-rendering: pixelated`.
- O autor dos jogos é JCCyC; a página diz isso no cabeçalho e no rodapé.
- Estatísticas: GoatCounter (script no fim do `<body>`, painel em jccyc.goatcounter.com).
  Os botões contam cliques como eventos com `data-goatcounter-click`:
  `jogar-<rom>` e `baixar-<rom>`, sem a versão, para somar entre versões. Jogo novo
  leva os dois atributos.

## Screenshots

Tire-os da ROM publicada, no openMSX (máquina `C-BIOS_MSX1`), com
`screenshot -raw` (320×240 com borda) e recorte a área ativa:
`convert shot.png -crop 256x192+32+24 +repage img/<rom>-titulo.png`.
Sem Xvfb não há renderizador; rode o openMSX com `xvfb-run -a`.

## Adicionar ou atualizar uma ROM

1. Copie a ROM final do jogo para a raiz do repositório. Se o jogo tem linhas de
   licença (Skyfighter, Terra Front), publique uma ROM licenciada só para cá, com o
   `licenserom.py` do jogo:
   `licenserom.py arquivo.rom "ONLINE GAMING ROM" "DO NOT DISTRIBUTE" >saida.rom`.
   Nunca a "PLAYTEST COPY".
2. Confira a versão: nos jogos daqui, a ROM começa com `AB` e os bytes em `0010h` são
   maior, menor e patch. `xxd -s 16 -l 3 arquivo.rom` → `01 02 04` = 1.2.4.
3. Jogo novo: acrescente o `<li class="jogo">` no `index.html`, copiando um dos
   existentes, as chaves `<rom>`, `<rom>.alt.titulo` e `<rom>.alt.jogo` em `TEXTOS`
   (pt e en) e os dois screenshots em `img/`.
4. Não renomeie ROMs já publicadas: os links do WebMSX podem ter sido compartilhados.
5. Zip para download, na raiz, com o nome que o Makefile do jogo gera:
   Palavrale → `make zip` (`pvrale_X_Y_Z.zip`); Skyfighter e Terra Front →
   `make freeware` (`<rom>_X_Y_Z_freeware.zip`). Ao trocar de versão, apague o zip
   antigo (`git rm`) e troque o `href` do botão "Baixar".
6. Atualize a tabela de jogos do `README.md`.
7. Commit com a versão na mensagem (por exemplo "Palavrale 1.2.5").

Depois do push, confira o CORS da ROM publicada com
`curl -sI https://<usuário>.github.io/playhere/arquivo.rom | grep -i access-control`
ou abra o jogo pela página: se ele carregar no WebMSX, o CORS está funcionando.

## "Atualize as versões dos jogos"

Quando o dono disser "atualize as versões dos jogos" (ou algo equivalente), faça o
roteiro inteiro sem pedir confirmação a cada passo, inclusive o commit (nunca o push).

Os repositórios dos jogos **têm de estar** nestes caminhos, relativos à raiz deste
repositório; o roteiro depende disso. Se algum não estiver lá, pare e avise, sem
procurar em outro lugar:

| Jogo        | Repositório        | ROM (no repositório) | ROM aqui       | Zip                          |
|-------------|--------------------|----------------------|----------------|------------------------------|
| Palavrale   | `../msx/palavrale`  | `build/pvrale.rom`   | `pvrale.rom`   | `make zip` → `pvrale_X_Y_Z.zip` |
| Skyfighter  | `../msx/skyfighter` | `skyfight.rom`       | `skyfight.rom` | `make freeware` → `skyfight_X_Y_Z_freeware.zip` |
| Terra Front | `../msx/terrafront` | `terrafnt.rom`       | `terrafnt.rom` | `make freeware` → `terrafnt_X_Y_Z_freeware.zip` |

Só esses três. Nenhum outro jogo de `../msx/` entra aqui sem o dono pedir.

Para cada jogo:

1. `git status --short` no repositório do jogo. Se houver mudanças sem commit, pare e
   pergunte sobre esse jogo: o que se publica tem de bater com o código registrado.
2. `make` no repositório do jogo e leia a versão da ROM (`xxd -s 16 -l 3`).
3. ROM do site:
   - Palavrale: copie `build/pvrale.rom` para `pvrale.rom` como está.
   - Skyfighter e Terra Front: rode no repositório do jogo
     `<python> licenserom.py <rom> "ONLINE GAMING ROM" "DO NOT DISTRIBUTE" >../../playhere/<rom>`,
     com o mesmo Python que o `Makefile` do jogo usa (variável `PYTHON`, ou
     `python3` se não houver). Nunca a "PLAYTEST COPY".
   - Confira a versão da ROM copiada para cá.
4. Zip: rode o alvo da tabela (`make zip` ou `make freeware`).
5. Se a versão mudou: `git rm` do zip antigo, copie o novo para a raiz, troque o `href`
   do botão "Baixar" desse jogo no `index.html` e a linha dele no `README.md`.
6. Se a versão não mudou e a ROM é idêntica à publicada (`cmp`), deixe o jogo como
   está e diga isso no relatório.
7. Tire de novo o screenshot da tela-título (ver *Screenshots*) e só substitua
   `img/<rom>-titulo.png` se ele mudou. O de jogo fica, a menos que o dono peça.

No fim, um único commit com as versões na mensagem (por exemplo
"Terra Front 1.0.8, Skyfighter 2.0.2") e um relatório do que mudou em cada jogo.
Pare também se algum build falhar.
