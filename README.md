# Controle para robótica e drones

Projeto mecânico e visual de um controle portátil de alta densidade de comandos, pensado para operar robôs e drones em campo. A carcaça tem 234 × 195 mm na versão atual, compacta (a primeira tinha 250 mm), e reúne joysticks de 3 eixos, gimbals, botão de emergência físico, tela de 4,3" e dois links de rádio.

![Giro de 360° do controle](media/giro.gif)

[Assista à demonstração completa](media/demonstracao.mp4): giro de 360°, vista explodida e remontagem da versão de 234 mm.

> **Status (31/12/2026):** o primeiro protótipo impresso serviu para testar os comandos. O modelo ficou mais compacto, com 234 mm, e recebeu as correções vistas na montagem. As peças revisadas serão reimpressas. A placa principal está roteada (revisão r3), e o firmware já reage ao botão de emergência.

## Destaques

| Área | O que o projeto reúne |
|---|---|
| Comandos analógicos | 2 joysticks de 3 eixos, 2 gimbals e 6 potenciômetros |
| Comandos digitais | 10 toggles de rádio (8 longos na borda e no painel, 2 curtos nas laterais), 10 botões, 4 balancins de trim e seletor rotativo de 7 posições |
| Segurança | Botão de emergência físico, com guarda contra acionamento acidental |
| Rádio | Dois links independentes: um interno de 2,4 GHz, numa placa própria de dupla face, e um módulo removível |
| Acabamento | Carcaça preta, molduras e anéis brancos, alavancas, roscas e porcas cromadas |
| Energia | 2 células 18650 em série, removíveis, num suporte com molas parafusado na tampa, com BMS, carga pelo USB-C, porta de acesso e interruptor geral recuado |
| Conectividade | USB-C de painel na borda frontal (carga e joystick USB no PC) e conector circular de expansão |
| Ergonomia | Grips de TPU, botões traseiros, ponto único de alça no centro de massa e vibração nas empunhaduras |

## Etapas do projeto

| # | Etapa | Situação |
|---|---|---|
| 1 | Conceito e requisitos | Concluída |
| 2 | Projeto mecânico no Fusion 360 | Concluída |
| 3 | Preparação para impressão | Concluída |
| 4 | Primeiro protótipo impresso e montado | Concluída |
| 5 | Correções da montagem e versão compacta | Concluída |
| 6 | Placa principal roteada (revisão r3) | Concluída |
| 7 | Fabricação da placa e testes de bancada | Próxima |
| 8 | Reimpressão das peças revisadas e firmware completo | Depois |

### 1. Conceito e requisitos

O ponto de partida foi a lista de comandos que um operador precisa em campo: 2 joysticks de 3 eixos, 2 gimbals, 6 potenciômetros, 10 toggles, 10 botões e um botão de emergência físico, tudo num corpo portátil. O levantamento dos sinais deu de 31 a 39 entradas digitais. Por isso, um terceiro expansor de E/S entrou no projeto antes de qualquer peça existir. Um STM32H7 fica no centro, com dois links de rádio de 2,4 GHz independentes.

### 2. Projeto mecânico no Fusion 360

O controle inteiro foi modelado com os componentes reais: carcaça, comandos, placas e bateria. Cada versão passou por checagem de interferência entre as peças e pelos envelopes de movimento de joysticks e gimbals. O centro de massa foi calculado para decidir onde prender a alça.

[![Prévia do episódio 1: o projeto](media/20_ep01_previa.gif)](media/20_ep01_projeto.mp4)

[Episódio 1 · O projeto](media/20_ep01_projeto.mp4) (45 s): o desafio, a arquitetura e como o projeto foi conduzido.

### 3. Preparação para impressão

A carcaça foi dividida em peças para caber numa mesa de 220 mm, com encaixes cujas folgas saíram de corpos de prova impressos (0,025 mm por lado). Cada peça foi cruzada com todos os componentes do modelo antes de ir para a impressora, e os acabamentos brancos ganharam gabaritos de colagem.

### 4. Primeiro protótipo impresso e montado

As peças foram impressas em ASA, em 23 horas, com insertos de latão para os parafusos e marcações em relevo direto na peça. Depois vieram a montagem e a instalação dos componentes frontais. O protótipo não tem acabamento, porque o objetivo era validar encaixes, espaço interno e montagem.

[![Prévia do episódio 2: a primeira impressão](media/21_ep02_previa.gif)](media/21_ep02_impressao.mp4)

[Episódio 2 · A primeira impressão](media/21_ep02_impressao.mp4) (56 s): do CAD para a bancada.

| Peças impressas | Componentes |
|---|---|
| ![Peças impressas da carcaça e da tampa](media/22_impressao_foto_01.jpg) | ![Componentes antes da montagem](media/23_impressao_foto_05.jpg) |
| **Frente montada** | **Por dentro** |
| ![Frente do protótipo montada](media/24_impressao_foto_06.jpg) | ![Interior do protótipo com os componentes frontais](media/25_impressao_foto_08.jpg) |

### 5. Correções da montagem e versão compacta

O protótipo mostrou o que a tela não mostrava: o interruptor geral podia ser desligado pelo corpo do operador, as células da bateria ficavam soltas e alguns pontos quebraram. Tudo foi corrigido no modelo. Em seguida, o controle ficou 16 mm mais estreito (234 mm), e uma revisão de design abriu folgas, fechou a guarda da emergência e melhorou a troca de calor do rádio. Os detalhes estão em [Correções da montagem](#correções-da-montagem) e [Versão compacta](#versão-compacta).

### 6. Placa principal roteada

A placa principal foi desenhada no KiCad a partir do espaço do modelo 3D e chegou à revisão r3, sem erros na checagem de regras. O firmware já reage ao botão de emergência. Os detalhes estão em [Eletrônica em desenvolvimento](#eletrônica-em-desenvolvimento).

### Próximos passos

Gerar os arquivos de fabricação da placa, montar e testar na bancada, e reimprimir as peças revisadas.

## O controle

![Controle montado](media/01_controle.png)

| Painel | Traseira |
|---|---|
| ![Painel superior](media/02_painel.png) | ![Traseira](media/03_traseira.png) |

## Vista explodida

![Vista explodida](media/04_vista_explodida.png)

## Eletrônica em desenvolvimento

![Placa principal do protótipo, revisão r3](media/19_placa_principal.png)

O protótipo usa uma placa principal própria, de duas camadas, desenhada no KiCad para encaixar no espaço do controle.

- **Arquitetura:** a placa do microcontrolador encaixa por soquetes torneados, e três reguladores step-down vão soldados por pinos. Os módulos prontos (expansores de E/S, conversores analógicos externos, GPS, amplificador, BMS e link de rádio) ligam por chicote em conectores JST-PH. Cada conector tem a referência e a função na serigrafia.
- **Montagem à mão:** componentes SMD 0805 ou maiores e conectores de furo passante.
- **Encaixe mecânico:** o contorno, os furos e a posição dos conectores saem do modelo 3D. O STEP de cada revisão volta para o Fusion, onde a placa é cruzada com as peças vizinhas.
- **Roteamento:** autorroteador e scripts próprios, como um roteador em grade para as ligações que sobraram e vias de costura do terra. A checagem de regras não aponta erros nem ligações faltando.
- **Revisão r3:** as trilhas de energia ficaram mais largas, e a maior queda de tensão calculada caiu de 179 para 70 mV. O par USB passou a atravessar a proteção contra descargas antes de seguir ao microcontrolador.
- **Botão de emergência:** um contato corta a alimentação do rádio direto no hardware, sem depender do firmware. O outro avisa o processador. O firmware já reage ao STOP e tem um comando ARM para voltar a operar.
- **Próximos passos:** gerar os arquivos de fabricação e testar na bancada.

## Arquitetura prevista

```mermaid
flowchart LR
    C[Joysticks, gimbals, potenciômetros] --> MCU[Microcontrolador STM32H7]
    D[Toggles, botões e trims] --> IO[Expansores de E/S] --> MCU
    E[Botão de emergência] --> MCU
    MCU --> T[Tela de 4,3 polegadas]
    MCU --> H[LEDs, áudio e vibração]
    MCU --> L1[Link de rádio interno]
    MCU --> L2[Módulo de rádio removível]
    B[Bateria 2S] --> P[Gestão de energia] --> MCU
    MCU --> U[USB-C: joystick no PC]
```

A arquitetura elétrica ainda está em definição, e este diagrama pode mudar.

## Versão de protótipo

Para montar o primeiro protótipo à mão, o modelo ganhou uma versão própria. Ela usa a placa de desenvolvimento do microcontrolador e módulos prontos encaixados numa placa principal provisória. A placa definitiva, com tudo integrado, vem depois.

| Interior do protótipo | Tampa de acesso frontal |
|---|---|
| ![Interior do protótipo](media/10_interior_prototipo.png) | ![Tampa de acesso frontal](media/09_tampa_frontal.png) |

- **Acesso de desenvolvimento:** uma tampa na borda frontal abre para baixo, como um capô, e dá acesso às portas USB da placa de desenvolvimento e ao conector de gravação, sem abrir a tampa traseira. Ela gira em pinos impressos na própria peça e fecha com um parafuso.
- **USB-C de painel na frente:** a porta de uso final carrega a bateria e faz o controle aparecer no PC como joystick USB. Ela fica separada das ligações de desenvolvimento. O furo segue o contorno do encaixe do conector, com rebaixo interno para as travas.
- **Interruptor geral:** o jack de trainer saiu e deu lugar a um interruptor tipo gangorra, na borda inferior, ao lado do conector circular. Ele fica num rebaixo, para não ser desligado sem querer.
- **Fixação:** os pontos que são desmontados recebem insertos de latão aplicados a quente e parafusos Torx, com só duas pontas de chave no controle todo.

![Borda inferior com o interruptor geral](media/11_borda_inferior.png)

## Correções da montagem

Montar a primeira versão impressa mostrou problemas que o modelo na tela não deixava ver.

| Interruptor recuado | Suporte de bateria |
|---|---|
| ![Interruptor geral no rebaixo](media/15_nicho_interruptor.png) | ![Suporte de bateria na tampa, visto por dentro](media/16_suporte_bateria.png) |

- **Interruptor geral:** o controle é usado pendurado no pescoço, e o corpo do operador podia encostar na tecla e desligar tudo. O interruptor agora fica em pé, num rebaixo de 7,5 mm, com a mesma ideia dos toggles laterais. O conector circular foi 10 mm para o lado para abrir espaço.
- **Bateria:** as células ficavam soltas no compartimento. Um suporte comercial de duas células 18650, com molas, passa a ser parafusado numa travessa impressa na própria tampa. As células continuam removíveis pela porta, e o BMS fica do lado de dentro.
- **USB-C e antena:** os furos desceram 10,5 mm, porque os conectores batiam no suporte da tela.
- **Pontos que quebraram:** a dobradiça da tampa frontal e as quatro abas que unem as laterais ganharam mais material.

*O interruptor aparece como um bloco simplificado, até a peça real ser medida.*

## Versão compacta

Depois do primeiro teste dos comandos, o controle ganhou uma versão 16 mm mais estreita, com 234 mm. O leiaute é o mesmo. As paredes laterais entraram 8 mm de cada lado, e os comandos da borda foram reacomodados. Os giros, a vista explodida e as fotos da página já mostram esta versão; as imagens de interior, tampa frontal, peças soltas, gabaritos e suporte de bateria são da versão de 250 mm, onde nada mudou. A largura foi escolhida para manter as emendas e as peças centrais já testadas, e assim só as laterais precisaram ser refeitas.

| Versão de 234 mm | Guarda da emergência |
|---|---|
| ![Versão compacta de 234 mm](media/17_compacto_234.png) | ![Guarda do botão de emergência](media/18_guarda_emergencia.png) |

- **Avaliação do design:** a revisão aproveitou a reimpressão para corrigir folgas justas. O joystick ganhou mais espaço junto à tela, e os anéis brancos passaram a apoiar por inteiro na borda.
- **Emergência:** a guarda fechou do lado do operador, para o corpo não acionar o botão quando o controle está pendurado. O botão continua sobrando acima da guarda, para ser batido com a mão.
- **Calor do rádio:** o dissipador interno passa a tocar uma placa de alumínio na parede lateral, em vez de encostar só no plástico.
- **Checagem de colisões:** como a checagem dentro do Fusion travava o programa, as malhas de mais de mil peças passaram a ser exportadas e cruzadas num script à parte, em poucos segundos.

## Pronto para imprimir

![Peças impressas em vista explodida](media/13_pecas_impressas.png)

A carcaça, com 234 mm de largura (250 mm na primeira versão), não cabe numa mesa de impressão de 220 mm, então foi dividida:

- **Carcaça em 3 peças** (centro e duas laterais) e **tampa traseira em 3 peças**, com as emendas desencontradas para uma amarrar a outra.
- **Encaixes discretos, testados na impressora:** as folgas saíram de corpos de prova impressos em escala.
  - Nas paredes, impressas em pé, fica lingueta e ranhura com 0,025 mm por lado.
  - No painel e no piso da tampa, impressos deitados, a lingueta não imprimia bem e virou uma **meia-madeira chanfrada**. Ela imprime sem suporte, e por fora a emenda aparece só como um "V" fino de 0,4 mm.
  - Abas internas parafusadas completam a união.
- **Checagem de colisões:** cada peça impressa foi cruzada com todos os componentes do modelo. A revisão final achou e corrigiu sobras de material sobre a placa de desenvolvimento, uma película no furo do USB-C e a janela das molduras dos botões, que estava 0,2 mm justa.
- **Acabamentos brancos colados:** anéis dos joysticks e potenciômetros, molduras dos botões, quadros dos gimbals e moldura da tela são impressos à parte e colados no painel. Para cada tipo há um **gabarito de colagem** impresso. Ele encaixa no furo do painel, centra o acabamento com 0,15 mm de folga e o pressiona enquanto a cola seca.
- **Faces visíveis planas na mesa:** a guarda do botão de emergência, o compartimento da bateria, a baia do módulo de rádio e os pés são impressos à parte e colados depois. O encaixe é feito com cavilhas de filamento de 1,75 mm ou com uma aba na boca da peça. Assim a face externa do painel e do piso da tampa imprime apoiada na mesa. Só os rebaixos, como o dos grips e o da baia de rádio, levam suporte.
- **Trims dos gimbals:** usam placas prontas de dois botões. Os botões ficam fora do centro da placa, então cada placa foi posicionada para centrá-los sob o balancim, e é fixada por duas torres que descem do painel.
- Grips em TPU, demais peças em ASA.

![Gabaritos de colagem (vermelho) sobre o painel](media/14_gabaritos.png)

*Gabaritos de colagem em vermelho, posicionados sobre os acabamentos. Há um gabarito por tipo de acabamento, e o mesmo serve às peças iguais: por isso o outro anel de joystick aparece branco, sem gabarito.*

### Toggles laterais

Os toggles curtos das laterais ficam em rebaixos aprofundados. Assim a alavanca não passa da largura da carcaça, e a porca cromada fica escondida dentro do rebaixo.

![Toggle lateral no rebaixo](media/12_toggles_laterais.png)

## Desafios de projeto

### Densidade de comandos em 250 mm, e depois em 234

A largura da carcaça foi limitada a 250 mm e, na versão compacta, a 234 mm. O layout precisou acomodar todos os comandos, os envelopes de movimento e a eletrônica interna, com checagens de interferência entre os componentes.

### Superfícies e acabamento

As transições foram refinadas com base em revisão visual detalhada.

| Toggles da borda | Rebaixo lateral |
|---|---|
| ![Toggles da borda](media/05_chanfro_toggles.png) | ![Rebaixo](media/06_rebaixo_lateral.png) |

- As placas dos toggles deixaram de parecer peças aplicadas e passaram a ter cantos arredondados e transição contínua com a carcaça.
- Os toggles são do tipo usado em rádios Taranis, com alavanca, rosca e porca cromadas.
- Os toggles foram redistribuídos em espaçamento uniforme de 12,5 mm.
- Os rebaixos laterais foram remodelados para que as paredes sigam contínuas até a curva da carcaça.
- Os balancins ganharam acabamento fosco, setas em baixo relevo e divisão central.
- Os LEDs de status do painel foram retirados, porque a tela já mostra essas informações. Ficaram só os LEDs dos próprios botões.

### Alça e equilíbrio

O controle pesa perto de 1,9 kg e é usado pendurado no pescoço enquanto as mãos operam os gimbals. Foram estudados pontos de alça nas laterais, na tampa traseira e na borda inferior. Nas laterais, a alça cruzava os antebraços. Na tampa, ela raspava na carcaça. Na borda inferior, o controle pendia para a frente e forçava as mãos contra os gimbals.

A solução foi calcular o centro de massa e reorganizar o centro do painel em volta dele. Os potenciômetros passaram a seis, três de cada lado com 25 mm entre centros para caber os dedos. O seletor rotativo ficou no centro, e a alça prende num único olhal giratório logo abaixo. Por baixo do painel, o olhal fixa numa porca presa num alojamento sextavado, com disco de apoio e nervuras em cruz. Assim a força da alça se espalha pelo painel em vez de ficar só na rosca.

| Centro do painel | Olhal da alça |
|---|---|
| ![Centro do painel](media/07_centro_painel.png) | ![Olhal da alça](media/08_olhal_alca.png) |

### Orçamento de entradas e saídas

O levantamento dos sinais mostrou de 31 a 39 entradas digitais, conforme o tipo dos toggles. Dois expansores de 16 linhas não bastariam, e isso levou à inclusão de um terceiro, ainda na fase de CAD.

### Animação gerada por script

O vídeo de demonstração do topo da página foi produzido com scripts na API do Fusion 360, que posicionam peças e câmera a cada quadro e restauram o modelo ao final. Nesta atualização, os 228 quadros foram capturados direto da área de trabalho do Fusion em 720p, em lotes curtos para não travar o programa.

## Ferramentas

- Autodesk Fusion 360 e sua API em Python
- Claude Code, como apoio na automação do CAD
- FFmpeg, para montagem do vídeo

## Como foi feito

Requisitos, decisões de projeto e revisão visual foram conduzidos por mim. A execução no CAD, os scripts e parte da documentação foram feitos com apoio de IA.

## Sobre este repositório

Este repositório é apenas uma apresentação do projeto. Arquivos CAD, lista completa de materiais, esquemáticos e firmware não são públicos.

© Todos os direitos reservados. Veja [LICENSE](LICENSE).
