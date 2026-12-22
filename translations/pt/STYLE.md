# Guia de estilo · Português

Como o LastSave soa em português. Ler inteiro antes de traduzir; quando uma decisão se repetir em
várias telas, anotá-la aqui ou no `GLOSSARY.md`. As regras gerais (caber, estar localizado, não
quebrar nada) estão na skill `lastsave-localization`; este guia acrescenta o que é próprio do
português. O plano e as fontes: `docs/plans/portuguese-plan.md`.

## Para quem escrevemos

Um único português, `pt`, para o Brasil e para Portugal, como o `es` serve à América Latina e à
Espanha. **Base brasileira, escrita para ser lida em Portugal sem atrito.**

1. A palavra comum aos dois, quando existe (Ajustes, Capturas, Apagar, Pesquisar).
2. Senão, reformular para evitar a palavra que marca (sem «tela» nem «ecrã»: «página», «janela»).
3. Se não houver saída, ganha o Brasil (Controle, Compartilhar, Mouse) — e fica anotado no glossário.

Nada de gíria de um só país. Nem «show», «legal» (BR), nem «fixe», «giro» (PT).

## Tratamento: nenhum pronome

Nem *você* nem *tu*. É o que permite um português só.

- **Botões e itens de menu no infinitivo:** «Guardar», «Adicionar jogo», «Procurar jogos novos».
- **Instruções no imperativo de terceira pessoa:** «Escolha uma pasta», «Arraste as capturas
  para cá», «Tente de novo». É a forma que a Microsoft usa nos dois países. Nunca o imperativo de
  *tu* («Escolhe», «Arrasta»).
- **Descrições sem sujeito ou impessoais:** «Pode mudar isto depois», «É possível desfazer».
  Nunca «Você pode» nem «Podes».
- **Sem *seu/sua* nem *teu/tua* para as coisas do jogador.** Artigo definido: «a biblioteca»,
  «as sessões», «o perfil». Onde o inglês diz *my*, primeira pessoa com artigo: «A minha análise»,
  «Manter os meus dados».
- Linguagem inclusiva sem barras: não «bem-vindo(a)», mas «Boas-vindas ao LastSave»; não «Tem
  certeza?», mas «Apagar mesmo?» / «Quer mesmo…?» só quando inevitável.

## Gerúndio

Evitar o gerúndio progressivo quando há outra forma do mesmo tamanho: «Em pausa», «Próximo»,
«Importação em curso». Onde o gerúndio é a única forma curta (uma linha de carregamento,
«Carregando…»), ganha o Brasil. O estado *Playing* é «Jogando» (decidido no plano): um rótulo,
a palavra dos jogadores.

## Tom

O de `docs/vision.md`: caloroso, próximo, com graça e **sem culpa**. O LastSave não dá bronca por
um backlog longo nem por um jogo abandonado.

- Frases curtas. Um jogador passa os olhos, não lê.
- Piadas gamer onde o inglês também faz. Se a piada inglesa não funciona, escreve-se outra no mesmo
  espírito, sem gíria de um país. O Savvy fala como quem joga, não como um manual.
- Mensagens de erro dizem o que aconteceu e o que fazer, sem desculpas longas.

## Maiúsculas

Só no início, como numa frase. O inglês usa *Title Case* em botões e títulos («Add Game»); em
português não: «Adicionar jogo».

- Nomes próprios da app levam maiúscula: Modo Jogo, LastSave, Savvy.
- Rótulos em versalete (`uppercase` por CSS) escrevem-se em minúscula normal no JSON.

## Ortografia

Acordo Ortográfico de 1990: ação, atual, coleção, seleção, direção são iguais nos dois países. Nas
grafias duplas que o Acordo mantém (gênero/género, cronômetro/cronómetro, contato/contacto,
detectar/detetar) usa-se a brasileira, ou evita-se a palavra.

## Pontuação e tipografia

- Aspas: “ ” como no texto inglês.
- Porcentagem sem espaço, como em inglês: «63%».
- Reticências: o caractere «…», não três pontos.
- Sem ponto final em botões, títulos, itens de menu e rótulos. Com ponto em frases completas.
- Datas, horas e números nunca à mão: a app formata com `Intl` (`pt`, formato brasileiro: «14 de
  nov. de 2026», «em 3 dias»).

## O que não se traduz

- Nomes de jogos, gêneros, plataformas, empresas e eventos que vêm do IGDB.
- Marcas: Steam, Epic Games, GOG, Xbox, PlayStation, Nintendo, Microsoft Store, Discord,
  SteamGridDB, IGDB, LastSave, Savvy. «O LastSave» leva artigo masculino (o app / o programa).
- Teclas como vêm impressas na maioria dos teclados: Shift, Enter, Ctrl, Alt, Esc, Tab, F11.
- Botões de controle como o console imprime: A, B, X, Y, LB, RB, View, Menu.

## O que se escreve como o Windows diz

Quando o texto manda para uma tela do Windows, usam-se **as palavras exatas do Windows**. Onde o
Windows do Brasil e o de Portugal diferem, as duas, a brasileira primeiro:

| Inglês na app | Windows |
|---|---|
| Settings › Gaming › Captures | Configurações (Definições) › Jogos › Capturas — «Jogos › Capturas» e o interruptor «Gravar o que aconteceu» são iguais nos dois (verificado em support.xbox.com pt-BR/pt-PT, 2026-11-16) |
| Settings › Apps › Installed apps | Configurações (Definições) › Aplicativos (Aplicações) › … instalados(as) |
| Recycle Bin | Lixeira (Reciclagem) |
| Desktop (pasta) | Área de Trabalho (Portugal: Ambiente de Trabalho; ganha o Brasil) |
| System tray | «junto ao relógio» (BR *bandeja do sistema*, PT *tabuleiro do sistema*) |
| Start menu | menu Iniciar |
| Xbox Game Bar | Xbox Game Bar |

Ampliar a tabela a cada rota nova.

## Valores inseridos numa frase

«Moved to {{status}}», «Sorted by {{sort}}», «Ready to use {{recorder}}»: escreve-se a frase para
que **qualquer** valor caiba sem concordância de gênero ou número: «Estado: {{status}}»,
«Ordem: {{sort}}», «Pronto para usar {{recorder}}». Nunca se muda o rótulo para caber numa frase.

As opções da verificação de jogos novos juntam uma ação inteira com outra («{{first}} e mais
{{count}}», «{{first}}, adicionar {{hours}} de {{sources}}»): cada peça é uma frase completa, por
isso a junção funciona como uma lista.

Os substitutos de um título que falta («this game») traduzem-se como um sintagma que funcione onde
iria o título («este jogo»).

## Plurais

O `pt` segue a regra CLDR do Brasil: **0 fica em `_one`**, e `_many` serve para milhões exatos
(«1.000.000 de jogos»). Por isso:

- `_many` é uma cópia de `_other` quando não há nada de especial
  (`pnpm --filter lastsave l10n:check -- --fix-plurals`), ou leva o «de» dos milhões.
- **`_zero`** é permitido em qualquer grupo (o validador aceita-o porque o `pt` põe o 0 no
  singular). Usá-lo onde a contagem pode ser 0 com o número à vista: «Nenhum jogo», «Nenhuma
  sessão». Sem `_zero`, o 0 mostraria «0 jogo».
- `_one` pode escrever o número por extenso só se o 0 tiver `_zero`: «Um jogo».
