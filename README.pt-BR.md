# Super Mario Galaxy 2 para Xbox 360

[English](README.md) | **Português**

Port nativo e não oficial do jogo de Wii para Xbox 360 com RGH/JTAG. É um programa de Xbox 360, não um emulador.

![Escolha de arquivo](screenshots/01-file-select.png)
![Prólogo](screenshots/02-prologue.png)
![Bowser](screenshots/03-bowser.png)
![Castelo da Peach](screenshots/04-castle.png)
![Estação Celeste](screenshots/05-sky-station.png)
![Goombas](screenshots/06-goombas.png)

*Imagens capturadas em um Xbox 360 real, de uma versão em desenvolvimento.*

## Situação

Em desenvolvimento. A versão atual é a **0.4.2**, testada em um console real por quase 5 minutos: sem travar, sem falhas de
som e perto de 60 quadros por segundo quase o tempo todo. Uma versão anterior rodou 25 minutos sem travar.

### Novidades da 0.4.2

- **Som:** corrigida uma falha que podia deixar o jogo inteiro mudo. O registro deste teste no console não tem falhas de som
- **Desempenho:** a cena do Bowser gigante, no prólogo, fica lenta por cerca de 20 segundos, e não mais por um minuto
- **Fluidez:** corrigidas as pausas de 0,4 segundo que apareciam a cada 10 segundos na versão 0.4.1
- **Tela de comandos:** a abertura agora mostra o controle do Xbox 360, nos quatro idiomas

### Problemas conhecidos

- A cena do Bowser gigante ainda cai a uns 24 quadros por segundo no momento mais pesado
- Pausas curtas ao entrar em algumas cenas
- A maior parte do jogo ainda não foi jogada em um console real

## Recursos

- Até 1280×720, em 16:9 ou 4:3
- Inglês, espanhol, francês e português do Brasil
- Controle do Xbox, com os botões do Xbox mostrados no jogo
- Analógico direito como ponteiro do Wii Remote
- Vibração
- Menu dentro do jogo para idioma, resolução, som, brilho e controles

## Controles

| Xbox 360 | Ação |
|---|---|
| Analógico esquerdo | Andar |
| Analógico direito | Ponteiro (segurando LB: câmera) |
| A | Pular, confirmar |
| B ou RT | Atirar Fragmentos Estelares, voltar |
| X ou Y | Girar |
| LT | Agachar |
| RB | Centralizar o ponteiro |
| R3 | Câmera atrás do Mario |
| Direcional | Câmera |
| START / BACK | + / − |
| L3 + R3 | Configurações do port |
| BACK + START por 2 segundos | Sair |

## Importante

Este repositório não tem arquivos do jogo, executável nem código-fonte.
O port é baseado na versão americana do jogo e precisa dos arquivos da sua própria cópia.

## Créditos

- **FaceShip**: port do jogo para PC, a principal referência técnica (GPL-3.0-or-later)
- **SoftwareAura LLC**: port de Super Mario Sunshine para Xbox 360, base dos gráficos e de parte do som (MIT)
- **Projeto de descompilação de Luigi's Mansion**: dados de referência para as ferramentas de tradução do código (CC0)
- **Aileron**: fonte do menu de configurações (CC0)

Super Mario Galaxy 2 pertence à Nintendo. Este é um projeto de fã, sem ligação com a Nintendo ou a Microsoft.
