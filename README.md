# Jogue aqui

Jogos de MSX para jogar direto no navegador, sem instalar nada. Todos os jogos são de
autoria de JCCyC.

Este repositório hospeda, pelo GitHub Pages, as ROMs de jogos de MSX e uma página com
links que abrem cada jogo no [WebMSX](https://webmsx.org/), um emulador de MSX que
roda no navegador. O WebMSX baixa a ROM deste site e a carrega como um cartucho.

## Jogos

| Jogo        | Máquina | Arquivo        | Download                      | Descrição                                         |
|-------------|---------|----------------|-------------------------------|---------------------------------------------------|
| Terra Front | MSX1    | `terrafnt.rom` | `terrafnt_1_0_7_freeware.zip` | Tiro espacial contra ondas de naves inimigas      |
| Palavrale   | MSX1    | `pvrale.rom`   | `pvrale_1_2_4.zip`            | Jogo de adivinhação de palavras em português do Brasil |
| Skyfighter  | MSX1    | `skyfight.rom` | `skyfight_2_0_1_freeware.zip` | Duelo de naves entre asteroides, 1 ou 2 jogadores |

## Como jogar

Abra a página do site e clique em "Jogar" no jogo escolhido. O botão "Baixar" traz um zip com o
jogo em ROM, em BIN e em disquete (DSK), mais o manual, para usar em outro emulador (como o
openMSX) ou num MSX de verdade.

## Como funciona

A página monta cada link no formato:

```
https://webmsx.org/?M=MSX1A&P=RAMNORMAL,NODISK&ROM=<endereço da ROM>&ROM_FORMAT=Normal
```

O endereço da ROM é calculado a partir do endereço da própria página, então o site
funciona em qualquer domínio onde for publicado. O GitHub Pages serve os arquivos com
o cabeçalho CORS (`Access-Control-Allow-Origin`), que o WebMSX precisa para baixar a
ROM.
