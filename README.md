<p align="center">
  <img src="assets/logo/arcace-banner-1000x.png" alt="Arc Ace" width="1000">
</p>

Um jogo de memória eletrônico desenvolvido com **Arduino Nano** e **joystick** no laboratório **Física na Escola (FnEsc)**, do Departamento de Física da **Universidade Federal de Sergipe (UFS)**.

O jogador deve memorizar e reproduzir uma sequência de quatro direções indicada pelos **LEDs** e pelo **buzzer**. A cada rodada, uma nova direção é adicionada à sequência, aumentando progressivamente a dificuldade.

![prototipo do arc ace](assets/projeto/projeto.gif)

## Funcionamento

O jogo possui quatro direções possíveis:

| Direção  | LED      | Frequência |
| -------- | -------- | ---------- |
| Direita  | Azul     |     262 Hz |
| Esquerda | Vermelho |     294 Hz |
| Baixo    | Verde    |     330 Hz |
| Cima     | Amarelo  |     349 Hz |

A sequência é gerada aleatoriamente pelo Arduino.

Em cada rodada:

1. O sistema adiciona uma nova direção à sequência.
2. Os LEDs e o buzzer apresentam a sequência ao jogador.
3. O jogador reproduz a sequência utilizando o joystick.
4. Cada movimento recebe feedback visual e sonoro.
5. Se o jogador acertar, o contador da Apple Juice é incrementado.
6. Se o jogador errar, a partida termina e o contador é reiniciado.

O jogo suporta sequências de até **32 posições**.

## Controles

### Joystick

O joystick é responsável por detectar as quatro direções:

* **Direita**
* **Esquerda**
* **Baixo**
* **Cima**

Uma zona morta é utilizada para evitar que pequenas variações do joystick sejam interpretadas como movimentos.

Depois que uma direção é detectada, o sistema aguarda o retorno do joystick à posição central antes de aceitar o próximo movimento.

O joystick permite fazer combinações de movimentos como na diagonal e circular em atualizações futuras.

### Botões

O projeto possui três botões:

* **PLAY** — inicia uma partida.
* **STOP** — encerra a partida atual.
* **RESET** (joystick) — reseta o arduino e o apple juice

## LEDs e buzzer

Cada direção possui um LED correspondente.

Quando uma direção da sequência é apresentada:

1. O LED correspondente acende.
2. O buzzer reproduz o tom associado.
3. O LED é apagado e o buzzer é desligado.

O mesmo sistema de feedback é utilizado quando o jogador realiza uma jogada.

## Apple Juice

A **Apple Juice** é uma placa desenvolvida por Francisco Passos (@FrankSteps) no laboratório **Física na Escola (FnEsc)**, do Departamento de Física da **Universidade Federal de Sergipe (UFS)**, para auxiliar na utilização dos pinos do Arduino em projetos educacionais.

Neste projeto, ela é utilizada para usada para o criar o efeito de "pecorrer" dos leds no letreiro e controlar o contador de pontuação através de dois sinais:

* **CLOCK** — incrementa o contador.
* **RESET** — reinicia o contador.

A comunicação utiliza dois pinos digitais do Arduino:

```cpp
const int applejuice_clock = 10;
const int applejuice_reset = 11;
```

Mais informações sobre a Apple Juice e seu simulador:

[Apple Juice - github](https://github.com/FrankSteps/apple-juice-learning-board-simulator?utm_source=chatgpt.com)

## Hardware

O projeto utiliza:

* 1x Arduino Uno
* 1x Placa Apple Juice
* 1x Joystick analógico
* 10x para cada cor de led LEDs do tipo fosco (letreiro)
* 4x para cada cor de LEDs do tipo alto brilho (painel das posições/coordenadas) 
* Resistores de 220Ohms para cada LED
* 1x alto falante de ~3 polegadas
* 2x botões do tipo Sanwa
* 2x Display de sete segmentos 

### Modelo 3D

O case do ArcAce foi idealizado por Francisco e modelado e melhorado por Scarnera especificamente para este projeto.

![modelo3d-scarnera](assets/modelo-3d/modelo-3d.jpeg)

## Ligações

| Componente        | Pino do Arduino |
| ----------------- | --------------: |
| LED vermelho      |              D2 |
| LED amarelo       |              D3 |
| LED verde         |              D4 |
| LED azul          |              D5 |
| Alto falante      |              D6 |
| PLAY              |              D7 |
| STOP              |              D9 |
| Apple Juice CLOCK |             D10 |
| Apple Juice RESET |             D11 |
| Joystick X        |              A0 |
| Joystick Y        |              A1 |
| Joystick SW       |             D12 |

O pino **A3** é utilizado como fonte para a geração da semente do gerador de números aleatórios:

```cpp
randomSeed(analogRead(A3));
```

## Estrutura do projeto

```bash
arcace-arduino-memory-game/
├── assets
│   ├── colaboradores
│   │   ├── edvaldo.png
│   │   └── scarnera.png
│   ├── logo
│   │   ├── arcace-banner-1000x.png
│   │   ├── arcace-banner.png
│   │   └── arcace-logo.bmp
│   ├── projeto
│   │   ├── modelo-3d.jpeg
│   │   ├── projeto.gif
│   │   └── prototipo.jpeg
│   └── sla
│       └── chero.png
├── src
│   └── src.ino
├── tests
│   └── tests.ino
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Materiais Relacionados

### Apple Juice

Repositório da Apple Juice e seu simulador: [acesse clicando aqui](https://github.com/FrankSteps/apple-juice-learning-board-simulator)

## Importante

A integração do Apple Juice ao projeto ainda está em desenvolvimento. Logo logo o mesmo será integrado ao Arc ace.

## Licença

Este projeto está licenciado sob a **MIT License**. Consulte o arquivo [`LICENSE`](LICENSE) para obter o texto completo da licença.

## Colaboradores

| [<img src="https://avatars.githubusercontent.com/u/177877856?v=4" width="115"><br><sub>@franksteps</sub>](https://github.com/franksteps) | <img src="assets/colaboradores/scarnera.png" width="115"><br><sub>Scarnera Junior</sub> | <img src="assets/colaboradores/edvaldo.png" width="115"><br><sub>Edvaldo Alves</sub> |
| :--------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------: |
