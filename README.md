# COLHEITA ZERO — versão point-and-click (MSX2)

*O dia em que o açaí acabou* — Ver-o-Byte Studios, Belém do Pará.

Versão em teste do adventure no estilo dos jogos de verbos: aponte, clique, converse.
Um vírus destruiu as colheitas; atravesse Belém e chegue à Ilha do Mosqueiro antes que a fome chegue até você.

## Jogar no navegador (WebMSX)

**[Clique aqui para jogar](https://webmsx.org/?MACHINE=MSX2E&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/COLHEITA_ZERO_PC.rom&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)**

Na abertura, tecla **1** = Sobrevivência (com fome e pontos) ou **2** = Exploração.
Enquanto você escolhe, toca o tema da abertura, um lundu original: com o chip FM (MSX-MUSIC ou FM-PAC, que o
WebMSX já liga sozinho) ou, sem ele, no som padrão do MSX. O mesmo lundu volta, em tom maior, na chegada à
Ilha do Mosqueiro, e lento e dramático se a fome vencer. Durante o jogo, cada lugar tem o seu som de
ambiente: chuva no Beco, fogo na Presidente Vargas, a multidão na Almirante Barroso, o vento na BR-316, as
ondas no Furo das Marinhas...

| Controle | Mover o cursor | Clicar | Cancelar |
|---|---|---|---|
| Teclado | setas | ENTER ou ESPAÇO | ESC |
| Joystick (porta 2) | alavanca | botão A | botão B |
| Mouse (porta 1) | mouse | botão esquerdo | botão direito |

- Escolha um verbo e clique na cena. Sem verbo, o clique olha as coisas e anda pelas saídas.
- **USAR / DAR:** o verbo, o item da mochila e depois onde ou para quem.
- Atalhos: **I O P U D L A F S** = Ir, Olhar, Pegar, Usar, Dar, Ler, Abrir, Falar, Sistema; **1 a 8** = itens.
- **SISTEMA:** salvar (no disquete do link e por senha), carregar, senha, ajuda, sair.
- Funciona em MSX de 50 Hz e de 60 Hz: o personagem anda na mesma velocidade nos dois.
- **Troca de sala mais rápida** (novo): cerca de 1,5 segundo (antes, 2,2). A arte agora vai pronta, sem compactar,
  dentro do cartucho, que por isso ficou maior (640 KB).
- No Beco, o saqueador levanta o pau quando você tenta passar (nas duas edições).

## Trilha em WAV nos cartuchos PicoVerse 2350 e MSX Pico+ (novidade)

Quem tem o cartucho **PicoVerse 2350** ou o **MSX Pico+** pode ouvir uma trilha gravada, em WAV, no lugar do som
FM. Com ela, a abertura, cada região de Belém, a vitória e o fim de jogo têm a sua música, tocada pelo próprio
cartucho a partir do microSD. Sem o PicoVerse (outro cartucho, emulador,
os links do webmsx.org), deixe no som FM. Para ouvir a trilha no navegador, veja a seção seguinte.

No **PicoVerse 2350 com o Explorer 2.65 ou mais novo** e no **MSX Pico+** (software 2.13 ou mais novo), o jogo
reconhece o cartucho ao ligar e já começa com a trilha em WAV (a tecla **S** troca para o FM e de volta). Neles, os
**efeitos sonoros** também vêm em WAV, tocados por cima da música: pegar um item, erro, acontecimento, fome, tiro,
motor do carro, empurrão, abrir a lata e arrombar o armário. Num PicoVerse com Explorer mais antigo, aperte **S** na
abertura; aí os efeitos continuam no som do MSX. (O reconhecimento no PicoVerse foi feito pelo Cristiano, autor do
cartucho, no Explorer 2.65, a nosso pedido.) Ainda não testado num Pico+ de verdade; as ROMs maiores
(640 KB, 1.152 KB e os 2 MB da edição V9990) também ainda não foram testadas no PicoVerse nem no Pico+.

**[Baixe o pacote para o microSD](https://github.com/passaroii/colheita-zero-pc/raw/main/picoverse/COLHEITA_ZERO_PicoVerse.zip)**
(70 MB): a pasta `COLHEITA` com as três ROMs (MSX2, MSX2+ e V9990), as 8 músicas (WAV de 48 kHz, mono), os 9 efeitos e um `LEIAME.txt`.

1. Copie a pasta `COLHEITA` inteira para o microSD (as ROMs e os WAVs precisam ficar juntos).
2. No Explorer do PicoVerse, aperte F2, entre na pasta e aperte ENTER na ROM da sua máquina.
3. Deixe "Audio" em None e rode o jogo. A trilha liga sozinha (num Explorer anterior ao 2.65, aperte **S** na abertura).

A música sai pela saída de áudio do próprio PicoVerse: ligue-a ao amplificador ou à TV.
A edição V9990 usa dois cartuchos: o do jogo num slot e o do V9990 no outro.
Mais detalhes na [referência rápida dos cartuchos](docs/PicoVerse_PicoPlus_Referencia_Rapida.pdf) (PDF).

## Jogar no navegador com a trilha em WAV (novidade)

A **edição File-Hunter do WebMSX** imita o som do MSX Pico+. Com ela, o jogo reconhece o "cartucho" sozinho e toca
a trilha em WAV e os efeitos gravados, como num Pico+ de verdade:

- **[Jogar com a trilha em WAV (MSX2)](https://webmsx.file-hunter.com/?MACHINE=MSX2E&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/webmsx/COLHEITA_ZERO_PC_WebMSX_WAV.zip&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)**
- **[Jogar com a trilha em WAV (edição MSX2+)](https://webmsx.file-hunter.com/?MACHINE=MSX2PE&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/webmsx/COLHEITA_ZERO_PC_2MAIS_WebMSX_WAV.zip&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)**
- **[Jogar com a trilha em WAV (edição V9990)](https://webmsx.file-hunter.com/?MACHINE=MSX2E&PRESETS=V9990&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/webmsx/COLHEITA_ZERO_PC_V9990_WebMSX_WAV.zip&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)** (novo)

Cada link baixa 69 MB (o jogo e as músicas), então pode demorar um pouco para começar. A abertura mostra
"trilha em WAV do microSD"; a tecla **S** troca para o som FM e de volta. Também dá para baixar o zip da pasta
`webmsx` e arrastá-lo para a tela do [WebMSX File-Hunter](https://webmsx.file-hunter.com/).

## Edição MSX2+ (novidade)

**[Clique aqui para jogar a edição MSX2+](https://webmsx.org/?MACHINE=MSX2PE&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/COLHEITA_ZERO_PC_2MAIS.rom&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)**

O mesmo jogo, com o que o MSX2+ tem a mais:

- **Cenas com milhares de cores** (modo YJK do V9958): degradês no céu, no fogo e nas paredes, sem pontilhado.
- **Letra própria e estreita**, com todos os acentos dentro do cartucho (a maioria dos MSX2+ é japonesa e não tem á, ç, ã).
  Cabem 42 letras por linha.
- **Personagem desenhado como imagem** (novo): no estilo das cenas, de perfil, de frente e de costas, andando
  com 8 quadros. O tamanho segue a perspectiva de cada sala: ele diminui quando vai para o fundo, e passa por
  trás do saqueador e dos objetos que estão mais perto da câmera.
- **Poses de ação** (novo): ele agacha para pegar o que está no chão, estica o braço para pegar, usar ou dar, e
  fala virado para quem está conversando com ele.

A troca de sala ficou mais rápida (cerca de 1,7 segundo; antes, 3). Precisa de um MSX2+. Num MSX2 o cartucho avisa e para: lá, use `COLHEITA_ZERO_PC.rom`.

## Edição V9990 (novidade, em teste)

**[Clique aqui para jogar a edição V9990](https://webmsx.org/?MACHINE=MSX2E&PRESETS=V9990&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/COLHEITA_ZERO_PC_V9990.rom&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)**

O mesmo jogo, com a imagem feita pelo chip gráfico **V9990** (cartuchos NEO9990, GFX9000 e Video9000):

- **Cenas com 64 cores por sala**, escolhidas entre 32.768, na largura de 512 pontos.
- **Personagem desenhado como imagem**, com a perspectiva de cada sala e as poses de ação da edição MSX2+,
  e o saqueador com o pau.
- **Troca de sala em cerca de 1,4 segundo**: a arte vai direto do cartucho para o V9990.
- Som igual ao do cartucho do MSX2 (FM ou PSG, ambiente, temas; trilha em WAV no Pico+ e no PicoVerse 2350).
  **[Jogar no navegador com a trilha em WAV](https://webmsx.file-hunter.com/?MACHINE=MSX2E&PRESETS=V9990&MOUSE_MODE=1&ROM=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/webmsx/COLHEITA_ZERO_PC_V9990_WebMSX_WAV.zip&DISK=https://raw.githubusercontent.com/passaroii/colheita-zero-pc/main/CZ_SAVE.DSK)** (novo).

Precisa de um MSX2 (ou mais novo) com um V9990, e o monitor ligado na saída do V9990. O cartucho é uma MegaROM
ASCII8 de **2 MB**. Sem o V9990, o cartucho avisa e para. Testado nos emuladores openMSX e WebMSX; ainda não
testado num NEO9990 ou GFX9000 de verdade.

## Arquivos

- `COLHEITA_ZERO_PC.rom` — cartucho MegaROM ASCII8 de 640 KB para MSX2.
- `COLHEITA_ZERO_PC_2MAIS.rom` — edição MSX2+, MegaROM ASCII8 de 1.152 KB.
- `COLHEITA_ZERO_PC_V9990.rom` — edição V9990, MegaROM ASCII8 de 2 MB.
- `CZ_SAVE.DSK` — disquete vazio para salvar a partida (serve para as três edições).
- `webmsx/` — um zip por edição, com o cartucho, as 8 músicas e os 9 efeitos, para o WebMSX File-Hunter.

## Manual, tutorial e walkthrough

- [Como jogar num MSX de verdade](docs/COLHEITA_ZERO_Tutorial_MSX_Real.pdf) (PDF, A4, 6 páginas): o que baixar, onde pôr cada
  arquivo (PicoVerse 2350, MSX Pico+, outros cartuchos, V9990, Gotek ou disquete), como salvar e o que fazer se algo der errado.
- [Manual do Sobrevivente](docs/COLHEITA_ZERO_PC_Manual.pdf) (PDF, livreto A5): como jogar, controles, verbos, conversas,
  salvar e senha, e dicas — **sem a solução**.
- [Walkthrough completo](docs/COLHEITA_ZERO_PC_Walkthrough.pdf) (PDF, A4): mapa, itens, todas as soluções, as conversas,
  a rota de 700 pontos e os três finais — **contém a solução do jogo**.
- [Referência rápida PicoVerse 2040, PicoVerse 2350 e MSX Pico+](docs/PicoVerse_PicoPlus_Referencia_Rapida.pdf)
  (PDF, A4): os três cartuchos lado a lado, teclas dos menus, cartão microSD, os comandos do WaveGame (porta 92h)
  e como usar a trilha em WAV do jogo.

![Beco da Cidade Velha](2_beco_saqueador.png)
![Conversa](3_conversa.png)
![Vitória](4_vitoria.png)
![Edição MSX2+](5_msx2mais.png)
![Edição V9990](6_v9990.png)
