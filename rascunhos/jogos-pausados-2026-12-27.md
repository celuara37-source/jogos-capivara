# Jogos pausados — 27/12/2026 22:30

Ordem do dono (27/12 22:28–22:29): pausar Royale, Clans e Fuscão Preto para dar
prioridade exclusiva ao Sobrevivência Urbana 3D (jogo do mendigo).
**Retomar quando o jogo do mendigo estiver 100%** — o gatilho é ele dizer que o
mendigo está 100% (v2 no ar + melhorias ordenadas), não uma data.

Os arquivos abaixo estão salvos no disco persistente (`~/workspace/your_files/`,
que sobrevive a reinícios da máquina). Nada deles está só no `/tmp`.
Conferidos em 27/12 22:30 — SHA1 batendo com o que foi publicado.

## 1. Capivara Maluca Royale — v73 NO AR

- Arquivo: `~/workspace/your_files/jogo-rpg-de-batalha-com-cartas/capivara-maluca-royale-v73.html`
- 8.991.094 bytes, SHA1 `4b66d89c3da681f748e7e6a0d4fe25d0b2b32f3e`
- Relatório: `~/workspace/your_files/jogo-rpg-de-batalha-com-cartas/RELATORIO-v73.md`
- Publicado 27/12 21:54: GitHub commit `94c540fc`, Vercel `dpl_GGsCiauVLpkxteGK8z34WBfYkyGu` — byte-idêntico nos dois.
- O que a v73 trouxe: 411 frases gaúchas (+100), Nome do Rei (15 caracteres),
  música por arena, vozes de carta 561→565, fim do som duplicado, 10 bugs
  corrigidos (missão "Derruba a Torre do Rei", export/import .json).
- Aberto para retomar: abandonar batalha da História mostrando a lista de modos
  é comportamento da v72 (não regressão); FPS no Baixo e som audível só o
  aparelho dele prova; vitória 1v1 não provada ao vivo.
- Vigia semanal de bugs (cron `vigia-bugs-capivara-maluca-royale`, segundas
  ~09:49) CONTINUA — é serviço agendado, não trabalho de construção.
- Próximo passo ao retomar: v74 (a definir com ele; nada pendente de entrega).

## 2. Capivara Clans — v57 NO AR

- Arquivo: `~/workspace/your_files/jogo-de-construcao/jogo-de-construcao.html`
- 2.225.224 bytes, SHA1 `8d8537147c77038407b1aaa21ae6d35946774022`
- Publicado 27/12 21:40: GitHub commit `86305372`, Vercel
  `dpl_2y6944r3fW8c7dkBDk4zCS8R2ogk` — byte-idêntico nos dois.
- O que a v57 trouxe: Nome do Chefe (15 caracteres) + v55 B1 + v56
  gráficos/áudio + FIX-2 (BUG-2, BUG-6, 14 itens) + onda 1 3D + FIX-3 + onda 2.
- Aberto para retomar: FPS no Baixo e provas visuais (cratera/fumaça, grama
  balançando) só o aparelho dele prova; backup Litehost segue na v55 B1
  (atualização pendente).
- Próximo passo ao retomar: v58 (a definir com ele; nada pendente de entrega).

## 3. Corrida do Fuscão Preto — v76.1 NO AR

- Arquivo: `~/workspace/your_files/corrida-do-fuscao-preto/corrida-do-fuscao-preto.html`
- 26.664.200 bytes, SHA1 `b9d95affe920497a98e5302400d41554e59f671b`
- Partes do jogo (6 partes + loader): `~/workspace/games/` — arquivos
  `paths-fuscao-v761*.txt` e `paths-fuscao-v761b*.txt` (índices das partes).
- Publicado 27/12 00:43: GitHub + Vercel, byte-idêntico (8 cartões de aprovação:
  6 partes + loader + landing; 3 partes falharam na 1ª vez e foram reenviadas).
- O que a v76.1 trouxe: conserto dos MP3 da rádio (MIME
  `application/octet-stream` → `audio/mpeg`, sweep 363/363), 301 carros,
  1.051 frases do narrador, colisão traseira, replay com R, Pampa de Ouro.
- Aberto para retomar: vitória em 1º lugar não provada ao vivo (melhor 3º);
  som e FPS reais só o aparelho dele prova; realismo ainda é 3D estilizado,
  não fotorrealismo (limite honesto já dito a ele).
- Próximo passo ao retomar: v77 (a definir com ele; nada pendente de entrega).

## O que NÃO foi pausado

- Sobrevivência Urbana 3D (prioridade #1, única coisa trabalhando).
- Os jogos já publicados continuam no ar normalmente — a pausa é só no
  trabalho de construção, não nos links.
