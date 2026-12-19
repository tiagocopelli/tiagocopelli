# Tiago Lauriano Copelli

**Sistemas embarcados · Automação industrial · Desenvolvimento de software**

Desenvolvo firmware e aplicações para sistemas embarcados, automação industrial e Internet das Coisas (IoT), integrando hardware e software por meio de microcontroladores, sensores, atuadores e sistemas de comunicação.

Tenho experiência em projetos com ESP32, RP2040, STM32, C/C++, FreeRTOS e Python, incluindo controle de motores, gêmeos digitais, desenvolvimento de placas eletrônicas e interfaces de supervisão.

Concluí a **Residência Tecnológica em Desenvolvimento de Software Embarcado** pelo programa EmbarcaTech. Como projeto final, desenvolvi um gêmeo digital de um braço robótico. Criei um complemento em Python para o Blender que permite movimentar o braço físico pela interface 3D e acompanhar no modelo virtual os comandos enviados pelos botões da placa PCB.

Na **Residência Tecnológica em Desenvolvimento Web3**, participo da criação de uma plataforma de inspeção e conformidade de ativos industriais. O projeto usa blockchain e contratos inteligentes para rastrear o histórico das inspeções e verificar a integridade dos registros.

Sou técnico em Mecatrônica pelo SENAI e tecnólogo em Análise e Desenvolvimento de Sistemas pela Universidade Anhembi Morumbi. Atualmente, curso a especialização em Mecatrônica na Unicamp e a Licenciatura em Computação na Universidade Estadual de Londrina (UEL).

[LinkedIn](https://www.linkedin.com/in/tiago-lauriano-copelli-6803692a3/) · [Todos os repositórios](https://github.com/tiagocopelli?tab=repositories)

## Projetos em destaque

| [Simulador industrial de controle de motores](https://github.com/tiagocopelli/Industrial-motor-control-simulator) | [Gêmeo digital de um braço robótico](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados) |
| --- | --- |
| [![Supervisório com gráficos de velocidade, saída do PID, corrente e torque](https://raw.githubusercontent.com/tiagocopelli/Industrial-motor-control-simulator/main/docs/imagens/supervisorio.jpg)](https://github.com/tiagocopelli/Industrial-motor-control-simulator) | [![Modelo do braço robótico e painel de controle no Blender](https://raw.githubusercontent.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados/main/docs/imagens/blender.jpg)](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados) |
| O **ESP32** executa o controle PID de um motor virtual de 24 V. Pelo supervisório, é possível variar a carga, acompanhar a resposta do motor e exportar os resultados para Excel. | O **Raspberry Pi Pico W** conecta o braço físico ao Blender por Wi-Fi. Mover os controles na tela aciona os servos. Pressionar os botões da bancada atualiza o modelo 3D. |
| C · Assembly Xtensa · Fortran · Object Pascal | C · FreeRTOS · Python · UDP |
| [Ler o artigo](https://github.com/tiagocopelli/Industrial-motor-control-simulator/blob/main/Artigo_Simulador_Industrial_de_Motores.pdf) | [Ver a demonstração](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados/blob/main/Demonstracao.gif) |

## SBESC 2025 — Embedded Systems Competition (ESC)

Apresentei o **BitControl**, um controle físico para o Blender baseado no RP2040. Quando o usuário alterna entre os modos Objeto, Edição e Escultura, o complemento detecta a mudança e atualiza os atalhos dos botões automaticamente. O controle envia os atalhos por USB HID e recebe as mudanças de perfil por USB CDC.

## Eletrônica e IoT

- **[Shield para BitDogLab](https://github.com/tiagocopelli/Shield-BitDogLab)** — Placa de expansão para prototipagem com entradas e saídas adicionais, controle de motores CC e comunicação USB–TTL.
- **[Placa com ESP8266](https://github.com/tiagocopelli/Placa-ESP8266-Modelo-2)** — Projeto de circuito impresso no EasyEDA, do esquema elétrico ao roteamento das trilhas.
- **[AeroNode DePIN](https://github.com/tiagocopelli/AeroNode-DePIN)** — Projeto de hackathon que integra telemetria ambiental do ESP32 a contratos inteligentes para registrar dados de qualidade do ar.

## Competências técnicas

| Área | Tecnologias e ferramentas |
| --- | --- |
| Linguagens | C, C++, Python, Object Pascal, Fortran, Assembly Xtensa e Solidity |
| Microcontroladores | ESP32, ESP8266, STM32 e RP2040 |
| Sistemas embarcados | FreeRTOS, ESP-IDF, Pico SDK e TinyUSB |
| Comunicação | UART, SPI, I²C, USB HID/CDC, Bluetooth Low Energy (BLE), TCP e UDP |
| Eletrônica | EasyEDA, projeto de placas de circuito impresso (PCBs), sensores e atuadores |
| Desenvolvimento | Git, GitHub, Docker, CMake e VS Code |
| Modelagem 3D | Blender e sua API Python |
| Blockchain | Solidity, Foundry e contratos inteligentes |
