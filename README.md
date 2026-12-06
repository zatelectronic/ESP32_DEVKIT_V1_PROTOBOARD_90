<div align="center">

<img src="imagem_1.png" alt="ESP32 DEVKIT V1 PROTOBOARD 90° — render 3D" width="920"/>

# ESP32 DEVKIT V1 PROTOBOARD 90°

### ESP32 DevKit V1 de 30 pinos em pé na protoboard

**30 pinos acessíveis · módulo removível · mais espaço para prototipar**

[![KiCad 10](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB de 2 camadas](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#dados-da-pcb)
[![Montagem PTH](https://img.shields.io/badge/Montagem-PTH-blueviolet)](#lista-de-materiais)
[![Parceria NextPCB](https://img.shields.io/badge/Fabricado%20em-parceria%20com%20NextPCB-e53935)](#parceria-nextpcb)

**Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil**

</div>

---

## Índice

- [Visão geral](#vis%C3%A3o-geral)
- [Parceria NextPCB](#parceria-nextpcb)
- [Renders 3D](#renders-3d)
- [Dados da PCB](#dados-da-pcb)
- [Funcionalidades](#funcionalidades)
- [Pinagem da barra J1](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Verso da placa](#verso-da-placa)
- [Montagem](#montagem)
- [Cuidados elétricos e compatibilidade](#cuidados-el%C3%A9tricos-e-compatibilidade)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Fabricar na NextPCB](#fabricar-na-nextpcb)
- [Revisões e verificações](#revis%C3%B5es-e-verifica%C3%A7%C3%B5es)
- [Autor e termos de uso](#autor-e-termos-de-uso)

---

## Visão geral

A ESP32 DevKit V1 é uma placa de desenvolvimento larga. Nesta adaptação ela fica em pé: duas barras fêmeas mantêm o módulo removível e um header de borda a 90° leva os 30 pinos à protoboard. A placa ocupa uma única fileira de contatos, liberando a área central para sensores, jumpers e circuitos.

A placa inclui keepout sem cobre sob a antena do ESP32-WROOM-32 e um guia impresso com funções GPIO, ADC, touch, UART, I²C, SPI, DAC e pinos de boot. A pinagem está identificada nas duas faces para facilitar montagem e consulta em bancada.

### Para que serve

- Desenvolver protótipos com acesso fácil aos sinais do módulo.
- Montar sensores, displays e circuitos auxiliares sem cobrir o centro da protoboard.
- Usar a placa de desenvolvimento de forma removível, sem soldá-la diretamente ao adaptador.
- Consultar a pinagem durante a montagem sem depender de uma folha separada.

## Parceria NextPCB

Este projeto foi desenvolvido por **Kenneth Zat (KennethZat), da ZAT ELECTRONIC, em colaboração com a [NextPCB](https://www.nextpcb.com/)**. A PCB apresentada neste projeto foi fabricada pela NextPCB. A parceria conecta o projeto eletrônico à fabricação da placa e torna possível compartilhar com a comunidade o processo e os arquivos de hardware.

Agradeço à equipe da **NextPCB** pelo apoio ao projeto e por contribuir para que esta solução chegue a makers, estudantes, professores e entusiastas de eletrônica. 🇧🇷🤝🌏

## Renders 3D

<div align="center">

<img src="imagem_2.png" alt="Vista 3D montada de ESP32 DEVKIT V1 PROTOBOARD 90°" width="84%"/>

*Vista montada: módulo encaixado no adaptador e conector lateral para a protoboard.*

<img src="imagem_3.png" alt="Verso de ESP32 DEVKIT V1 PROTOBOARD 90° com guia de pinos" width="84%"/>

*Verso da placa: identificação e consulta das funções dos pinos.*

</div>

## Dados da PCB

| Parâmetro | Especificação |
|---|---|
| Módulo compatível | ESP32 DevKit V1 DOIT · ESP32-WROOM-32 · versão de 30 pinos |
| Dimensões | 93,22 × 51,97 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH/THT) |
| Header da protoboard | 1×30 a 90° · passo 2,54 mm |
| Soquetes do módulo | 2 barras fêmeas 1×15 · fileiras a 25,4 mm |
| Roteamento | Sinais em uma face, sem vias; zona(s) GND conforme especificação da revisão |
| Ferramenta CAD | KiCad 10 |
| Revisão atual | R01 · 14/11/2026 |

> **Compatibilidade mecânica:** esta revisão considera fileiras separadas por 25,4 mm. Existem clones ESP32 DevKit V1 com espaçamento de 22,86 mm. Meça seu módulo antes da montagem. GPIO trabalham em 3,3 V e não toleram 5 V.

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

## Verso da placa

(mapa dos GPIO)

Como ler: `ADC2_3` = ADC2 canal 3; `T3` = touch 3; `IN` = só entrada (GPIO34/35/36/39, sem pull-up interno); `boot` = pino de strapping (GPIO0*, 2, 5, 12, 15) — evite carga que force nível no boot. *GPIO0 não sai no DevKit de 30 pinos.

## Montagem

e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas da revisão R01 registram verificações de correspondência esquemático/PCB, legibilidade da serigrafia, keepout da antena e folgas entre redes. Reexecute ERC e DRC no KiCad antes de uma nova fabricação e confirme o espaçamento do seu módulo.

## Cuidados elétricos e compatibilidade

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

## Arquivos do projeto

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [`production/ESP32_DEVKIT_V1_PROTOBOARD_90__ESP32_DevKit_V1_30_pinos_em_pé_na_protoboard_R01.zip`](production/ESP32_DEVKIT_V1_PROTOBOARD_90__ESP32_DevKit_V1_30_pinos_em_pé_na_protoboard_R01.zip) |
| Projeto KiCad | [`ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pro`](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pro) |
| PCB | [`ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pcb`](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [`ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_sch`](ESP32_DEVKIT_V1_PROTOBOARD_90.kicad_sch) |
| Renders e imagens | [`imagem_1.png`](imagem_1.png), [`imagem_2.png`](imagem_2.png), [`imagem_3.png`](imagem_3.png) |
| Modelos 3D | pasta [`packages3D/`](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R01.md](LEIA-ME_REVISAO_R01.md) |

> O projeto utiliza KiCad 10 e bibliotecas padrão do KiCad junto a bibliotecas ZAT. Em outro computador, configure as bibliotecas ZAT referenciadas no projeto para visualizar e editar todos os símbolos, footprints e modelos corretamente.

## Fabricar na NextPCB

O pacote ZIP acima contém camadas Gerber e arquivos de furação PTH/NPTH. Para solicitar a fabricação:

1. Baixe o ZIP da revisão indicada e envie os arquivos Gerber na página de pedido da [NextPCB](https://www.nextpcb.com/).
2. Confira dimensões, número de camadas, contorno e arquivos de furação no visualizador antes de confirmar as opções do pedido.
3. Consulte as instruções oficiais da NextPCB: [como fazer um pedido de PCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Este repositório é a referência para a revisão indicada. Se editar a PCB no KiCad, gere novamente os Gerbers e a furação a partir dos arquivos atualizados e inspecione o resultado antes de encomendar.

## Revisões e verificações

As notas R01 registram correspondência esquemático/PCB, serigrafia, keepout da antena e folgas entre redes. Rode ERC e DRC no KiCad 10 antes de gerar novos arquivos.

## Autor e termos de uso

Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil · [GitHub: ZAT ELECTRONIC](https://github.com/zatelectronic) · [YouTube: @kennethzat](https://youtube.com/@kennethzat) · [Instagram: @zatelectronic](https://instagram.com/zatelectronic) · [LinkedIn: Kenneth Zat](https://linkedin.com/in/kennethzat)

O repositório disponibiliza os arquivos do projeto para consulta. Esta revisão não inclui um arquivo `LICENSE`; consulte o autor sobre os termos de redistribuição e fabricação de derivados.
