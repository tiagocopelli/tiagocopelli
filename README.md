# Tiago Lauriano Copelli

**Sistemas embarcados · Automação industrial · Desenvolvimento de software**

Desenvolvo firmware em C para microcontroladores como o ESP32 e o RP2040. Também crio aplicações para monitorar e controlar dispositivos em tempo real. Nos meus projetos, uso o FreeRTOS para coordenar tarefas e integro sensores e atuadores por meio de interfaces como I²C, SPI e UART.

Concluí a **Residência Tecnológica em Desenvolvimento de Software Embarcado** pelo programa EmbarcaTech. Como projeto final, desenvolvi um gêmeo digital de um braço robótico. Criei um complemento em Python para o Blender que permite movimentar o braço físico pela interface 3D e acompanhar no modelo virtual os comandos enviados pelos botões da placa PCB.

Sou técnico em Mecatrônica pelo SENAI e tecnólogo em Análise e Desenvolvimento de Sistemas pela Universidade Anhembi Morumbi. Atualmente, curso especialização em Mecatrônica na Unicamp.

[LinkedIn](https://www.linkedin.com/in/tiago-lauriano-copelli-6803692a3/) · [Todos os repositórios](https://github.com/tiagocopelli?tab=repositories)

## Projetos em destaque

| [Simulador industrial de controle de motores](https://github.com/tiagocopelli/Industrial-motor-control-simulator) | [Gêmeo digital de um braço robótico](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados) |
| --- | --- |
| [![Supervisório com gráficos de velocidade, saída do PID, corrente e torque](https://raw.githubusercontent.com/tiagocopelli/Industrial-motor-control-simulator/main/docs/imagens/supervisorio.jpg)](https://github.com/tiagocopelli/Industrial-motor-control-simulator) | [![Modelo do braço robótico e painel de controle no Blender](https://raw.githubusercontent.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados/main/docs/imagens/blender.jpg)](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados) |
| O **ESP32** executa o controle PID de um motor virtual de 24 V. Pelo supervisório, é possível variar a carga, acompanhar a resposta do motor e exportar os resultados para Excel. | O **Raspberry Pi Pico W** conecta o braço físico ao Blender por Wi-Fi. Mover os controles na tela aciona os servos. Pressionar os botões da bancada atualiza o modelo 3D. |
| C · Assembly Xtensa · Fortran · Object Pascal | C · FreeRTOS · Python · UDP |
| [Ler o artigo](https://github.com/tiagocopelli/Industrial-motor-control-simulator/blob/main/Artigo_Simulador_Industrial_de_Motores.pdf) | [Ver a demonstração](https://github.com/tiagocopelli/Digital-Twin-Robo-com-Blender-e-Sistemas-Embarcados/blob/main/Demonstracao.gif) |

## Eletrônica e IoT

- **[Shield para BitDogLab](https://github.com/tiagocopelli/Shield-BitDogLab)** — Placa de expansão para prototipagem com entradas e saídas adicionais, controle de motores CC e comunicação USB–TTL.
- **[Placa com ESP8266](https://github.com/tiagocopelli/Placa-ESP8266-Modelo-2)** — Projeto de circuito impresso no EasyEDA, do esquema elétrico ao roteamento das trilhas.
- **[AeroNode DePIN](https://github.com/tiagocopelli/AeroNode-DePIN)** — Projeto de hackathon que integra telemetria ambiental do ESP32 a contratos inteligentes para registrar dados de qualidade do ar.
