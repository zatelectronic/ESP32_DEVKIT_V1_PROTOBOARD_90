<div align="center">

<img src="imagem_1.png" alt="ESP32 DEVKIT V1 PROTOBOARD 90° — render 3D" width="920"/>

# ESP32 DEVKIT V1 PROTOBOARD 90°

### ESP32 DevKit V1 de 30 pinos, em pé na protoboard

**30 pinos expostos · encaixe removível · mais espaço para criar**

[![KiCad](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#especifica%C3%A7%C3%B5es-da-pcb)
[![Montagem](https://img.shields.io/badge/Montagem-100%25%20PTH-blueviolet)](#lista-de-materiais)
[![Parceria](https://img.shields.io/badge/Parceria-NextPCB-e53935)](#parceria-nextpcb-e-zat-electronic)
[![Projeto](https://img.shields.io/badge/Projeto-ZAT%20ELECTRONIC-black)](https://github.com/zatelectronic)
[![Brasil](https://img.shields.io/badge/Projetado%20no-Brasil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b)](.)

**ZAT ELECTRONIC × NextPCB** · Projeto de hardware aberto · Osasco, Brasil

</div>

---

## Uma parceria que transforma uma ideia em placa

A **ZAT ELECTRONIC** e a **NextPCB** estão juntas neste projeto para aproximar o projeto eletrônico da fabricação de PCB. Esta placa faz parte de uma família de adaptadores de protoboard criada para resolver um problema cotidiano de makers e educadores: o espaço ocupado pelas placas de desenvolvimento durante a prototipagem.

### O conceito em uma frase

> Uma transformação fácil de demonstrar: módulo largo deitado → módulo vertical com acesso aos 30 pinos.

### Sobre o projeto

Esta placa adapta uma ESP32 DevKit V1 de 30 pinos para montagem vertical em protoboard. A placa de desenvolvimento fica removível em duas barras fêmeas; na borda, um conector macho de 30 pinos a 90° leva todos os sinais à protoboard. O resultado libera a área central para sensores, jumpers e circuitos experimentais.

O layout reserva uma área sem cobre sob a antena do ESP32-WROOM-32. Na frente, os sinais estão identificados e os GND ficam destacados; no verso, um mapa organiza funções GPIO, ADC, touch, UART, I²C, SPI, DAC e pinos de boot. A geometria considera a versão com 25,4 mm entre as fileiras do módulo.

## Parceria NextPCB e ZAT ELECTRONIC

### Engenharia aberta. Fabricação profissional. Conhecimento compartilhado.

Esta colaboração dá visibilidade ao caminho completo do hardware: **conceito → esquemático → PCB → fabricação → montagem → demonstração**. Os arquivos do projeto estão organizados para que a equipe de marketing e a comunidade técnica possam explorar tanto a solução quanto os detalhes de engenharia.

| O que torna o projeto uma boa história | O que o público pode acompanhar |
|---|---|
| Solução visual e fácil de entender | Da placa renderizada à PCB fabricada |
| Arquivos KiCad e pacote Gerber disponíveis | Leitura do pacote de produção e da serigrafia |
| Montagem 100% por furos (PTH) | Montagem, encaixe do módulo e inserção na protoboard |
| Pinagem e notas técnicas impressas na própria placa | Demonstração prática e dicas de uso seguro |
| Aplicação em educação, makerspaces e prototipagem | Um projeto aberto criado no Brasil |

### Conteúdo editorial da parceria

A história pode ser apresentada em formatos complementares, conforme o calendário combinado entre as equipes:

- **Vídeo principal:** objetivo do adaptador, arquivos de fabricação, placa recebida, montagem e demonstração.
- **Vídeos curtos:** encaixe do módulo, conexão à protoboard e destaques de design.
- **Publicações sociais:** renders, bastidores, detalhes técnicos e chamada para o repositório.
- **Projeto aberto:** arquivos de hardware e instruções acessíveis à comunidade.

> O README documenta a parceria confirmada. Os links de campanha e materiais finais de divulgação poderão ser acrescentados quando publicados.

## Galeria de renders

<div align="center">

<img src="imagem_2.png" alt="ESP32 DevKit V1 · 30 pinos montado no adaptador — vista 3D" width="86%"/>

*Vista montada: módulo removível, placa adaptadora e conector de borda a 90°.*

<img src="imagem_3.png" alt="Verso da placa com mapa de funções e identificação dos pinos" width="86%"/>

*Vista do verso: referência de sinais, alimentação e orientações de uso.*

</div>

## Destaques de engenharia

- **Pinagem direta e legível:** pino *n* do conector lateral corresponde ao pino *n* do módulo, conforme a orientação indicada no projeto.
- **Construção acessível:** montagem 100% por furos (PTH) com soquetes para remover e substituir a placa de desenvolvimento.
- **Referência incorporada:** nomes de pinos, GND em destaque e tabelas funcionais na serigrafia.
- **Projeto documentado:** esquemático hierárquico, layout PCB, modelos 3D e revisão registrados no repositório.
- **Pensado para prototipagem:** posicionamento vertical que devolve área de trabalho à protoboard.

## Especificações da PCB

| Parâmetro | Especificação |
|---|---|
| Placa compatível | ESP32 DevKit V1 DOIT · ESP32-WROOM-32 · versão de 30 pinos |
| Dimensões | 93,22 × 51,97 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH) |
| Conector para protoboard | 1×30 a 90° · passo 2,54 mm |
| Soquetes do módulo | 2 barras fêmeas 1×15 · fileiras a 25,4 mm |
| Estratégia de roteamento | Sinais em uma face, sem vias; zona GND conforme descrito nas notas do projeto |
| Ferramenta CAD | KiCad 10 |
| Revisão documentada | R01 · 14/11/2026 |

## Arquivos para fabricação e projeto

O repositório inclui o projeto KiCad editável, esquemático, PCB, renderizações 3D, modelos STEP e um pacote ZIP de produção. O ZIP contém os arquivos Gerber e de furação preparados para cotação e revisão de fabricação.

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [production/ESP32_DEVKIT_V1_PROTOBOARD_90__ESP32_DevKit_V1_30_pinos_em_pé_na_protoboard_R01.zip](production/ESP32_DEVKIT_V1_PROTOBOARD_90__ESP32_DevKit_V1_30_pinos_em_pé_na_protoboard_R01.zip) |
| Projeto KiCad | [ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pro](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pro) |
| Placa PCB | [ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pcb](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_sch](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_sch) |
| Modelos 3D | [packages3D/](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R01.md](LEIA-ME_REVISAO_R01.md) |

### Fabricação na NextPCB

1. Baixe o ZIP de produção indicado acima.
2. Abra a página de pedido da [NextPCB](https://www.nextpcb.com/) e envie os arquivos Gerber.
3. Confira os parâmetros interpretados pelo sistema — dimensões, número de camadas e demais opções — antes de confirmar o pedido.
4. Consulte a [orientação oficial de pedido de PCB da NextPCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Antes de fabricar, confira a revisão, visualize os Gerbers e confirme as dimensões e o encaixe com o modelo físico específico da sua placa de desenvolvimento.

## Montagem e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas da revisão R01 registram verificações de correspondência esquemático/PCB, legibilidade da serigrafia, keepout da antena e folgas entre redes. Reexecute ERC e DRC no KiCad antes de uma nova fabricação e confirme o espaçamento do seu módulo.

## Projeto no GitHub

[Abrir o repositório ESP32_DEVKIT_V1_PROTOBOARD_90](https://github.com/zatelectronic/ESP32_DEVKIT_V1_PROTOBOARD_90) · [Canal YouTube](https://youtube.com/@kennethzat) · [Instagram](https://instagram.com/zatelectronic) · [LinkedIn](https://linkedin.com/in/kennethzat)

<details>
<summary><b>English brief for the NextPCB marketing team</b></summary>

This ZAT ELECTRONIC and NextPCB partner project adapts the 30-pin DOIT ESP32 DevKit V1 (ESP32-WROOM-32) for upright breadboard use. A removable socket carries the module, while a 1×30 right-angle header exposes the edge pins and helps free the central breadboard area. The PCB includes a copper-free antenna keepout and a printed GPIO reference. KiCad source, 3D renders, revision notes, and Gerber/drill production files are included. Campaign story: design, fabrication, assembly, fit check, and a live ESP32 prototype.

</details>

## Navegação

- [Funcionalidades e dados da placa](#funcionalidades)
- [Pinagem completa](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Montagem e cuidados elétricos](#montagem)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Galeria de renders](#galeria-de-renders)
- [NextPCB × ZAT ELECTRONIC](#parceria-nextpcb-e-zat-electronic)

---
## Funcionalidades
- ✅ **ESP32 DevKit V1 30 pinos** removível, em 2 barras fêmea 1×15
- ✅ **Barra 1×30 90°** na borda: **pino n da barra = pino n da DevKit** (1 → 30 da esquerda para a direita, vista de cima)
- ✅ Nome de cada pino na serigrafia (frente), **GND destacados em caixa** e **grupos** (GPIO · ENTRADA/SAÍDA · SÓ ENTRADA · GPIO · ADC · TOUCH)
- ✅ **Antena sem cobre embaixo**: área de keepout (sem trilha, via nem zona) sob a antena do WROOM-32
- ✅ **Verso didático com tabelas de traços** (letra ≥ 0,9 mm): mapa dos 25 GPIO (ADC · touch · UART · I2C · SPI · DAC · strapping), tabela de alimentação/controle e quadro de atenção 3,3 V
- ✅ Logos ZAT ELECTRONIC, KiCad e Open Source Hardware na frente
- ✅ Cantos arredondados (r = 1 mm)
- ✅ Roteamento numa camada só, **sem via**, sem cruzamentos; GND sólido no verso
- ✅ 3V3, VIN e GND com trilha de 0,6 mm (net class POWER); sinais 0,3 mm
- ✅ 100% THT · 2 camadas · **93,22 × 51,97 mm**

## Pinagem da barra J1 (vista de cima, da esquerda para a direita)

| J1 | Sinal | J1 | Sinal | J1 | Sinal |
|---|---|---|---|---|---|
| 1 | 3V3 | 11 | GPIO21 (SDA) | 21 | GPIO32 |
| 2 | GND | 12 | GPIO3 (RX0) | 22 | GPIO33 |
| 3 | GPIO15 | 13 | GPIO1 (TX0) | 23 | GPIO25 (DAC1) |
| 4 | GPIO2 | 14 | GPIO22 (SCL) | 24 | GPIO26 (DAC2) |
| 5 | GPIO4 | 15 | GPIO23 | 25 | GPIO27 |
| 6 | GPIO16 (RX2) | 16 | EN | 26 | GPIO14 |
| 7 | GPIO17 (TX2) | 17 | GPIO36 (VP) | 27 | GPIO12 |
| 8 | GPIO5 | 18 | GPIO39 (VN) | 28 | GPIO13 |
| 9 | GPIO18 | 19 | GPIO34 | 29 | GND |
| 10 | GPIO19 | 20 | GPIO35 | 30 | VIN |

## Verso da placa (mapa dos GPIO)

Como ler: `ADC2_3` = ADC2 canal 3; `T3` = touch 3; `IN` = só entrada (GPIO34/35/36/39, sem pull-up interno); `boot` = pino de strapping (GPIO0*, 2, 5, 12, 15) — evite carga que force nível no boot. *GPIO0 não sai no DevKit de 30 pinos.

## Montagem
1. Solde as **2 barras fêmea 1×15** nos furos da DevKit (fileiras a 25,4 mm).
2. Solde a **barra 1×30 90°**: corpo plástico deitado sobre a placa, pinos saindo pela borda de baixo.
3. Encaixe a DevKit (USB para a esquerda, antena para a direita, pino 1 = 3V3 no quadrado) e espete a placa em pé na protoboard.

## Cuidados
- Lógica **3,3 V**, sem proteção: não ligue 5 V nos GPIO.
- **ADC2** (GPIO 0, 2, 4, 12–15, 25–27) não lê com o Wi-Fi ligado — use ADC1 (GPIO 32–39).
- **GPIO12** em HIGH no boot muda a tensão da flash: deixe-o livre ou em LOW ao ligar.
- **VIN** = 5 V (USB ou fonte externa). **3V3** é saída do regulador da DevKit — consumo externo limitado.
- Não coloque metal nem cobre perto da antena (lado direito).

## Lista de materiais
| Ref. | Qtd | Item | Footprint |
|---|---|---|---|
| U1 | 1 | ESP32 DevKit V1 DOIT 30 pinos (ESP32-WROOM-32) | ZAT_Board_Espressif:ESP32-DEVKIT-V1 |
| — | 2 | Barra fêmea 1×15 passo 2,54 mm (encaixe da DevKit) | nos furos do U1 |
| J1 | 1 | Barra de pinos macho 1×30 90° passo 2,54 mm | ZAT_Connector:PinHeader_1x30_P2.54mm_Horizontal_EdgeMount |

## Esquemático (KiCad 10)
| Pág. | Folha | Conteúdo |
|---|---|---|
| 1 | Capa (A2) | blocos, pinagem colorida da barra, vista da placa |
| 2 | ESP32 | U1 + global labels dos 30 pinos + **função de cada pino ao lado do label** + legenda |
| 3 | BARRA_90 | J1 1×30 90° com a função de cada pino |

## Arquivos
- `ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pro` — projeto KiCad 10 (bibliotecas globais KiCad + ZAT, sem pasta lib)
- `Zat_TitleBlock.kicad_wks` — moldura Zat Electronic

## Licença / autor
Projeto **Zat Electronic** — Kenneth Zat · Osasco/SP · hardware aberto.

*Revisão R01 — 2026-11-14 — KiCad 10.*
