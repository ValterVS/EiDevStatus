# Bancada do EiDevStatus

Este é o planejamento da Etapa 00. A placa e os módulos serão conferidos no Windows e na bancada quando a Etapa 01 for aprovada. Por relato do proprietário, o Windows enumerou `USB Serial Port (COM3)`, a placa tem 30 pinos e Micro USB, o OLED aguarda solda de pinos, não há ferro de solda e a protoboard está vazia. O modelo exato, a leitura do chip, o upload e a execução de firmware seguem pendentes.

## Inventário e teste isolado

| Item | Identificação e validação futura |
| --- | --- |
| ESP32 DevKit de 30 pinos e cabo Micro USB | Fotografar frente, verso, inscrições do módulo e conversor USB–serial. Conferir modelo, pinout, flash e cabo com dados. Testar placa sozinha com log serial conhecido. |
| Protoboard de 830 pontos | Com tudo desligado, conferir continuidade das fileiras e trilhos e verificar se a largura da placa permite acesso aos pinos dos dois lados. |
| OLED I²C de 0,96 pol., GND/VCC/SCK/SDA | Identificar SKU, controlador, tensão, endereço e pull-ups da placa pela documentação. Soldar headers por serviço ou pessoa habilitada. Rodar scanner com alimentação verificada e depois imagem conhecida com driver correto. Scanner confirma resposta I²C, não modelo do controlador. |
| 2 LEDs RGB de quatro terminais | Confirmar pinout e ânodo/cátodo comum por ficha ou multímetro em modo diodo, isolado. Testar um canal por vez com resistor próprio. |
| 5 LEDs vermelhos, 5 verdes e 5 amarelos | Selecionar um único LED discreto, confirmar terminais e queda direta `Vf`, dimensionar resistor e validar padrão de blink. Depois repetir nas demais cores se necessário. |
| Buzzer ativo e passivo, conforme inventário | Confirmar tipo, polaridade, tensão, corrente e arquitetura (módulo ou transdutor) pela marcação. Só então avaliar sinal contínuo ou PWM e necessidade de driver conforme datasheet. Medir em teste isolado com volume e duração limitados. |
| 6 botões de pressão | Identificar pares já unidos e atuação com continuidade. Testar botão único em entrada confirmada e com pull-up, validar leituras e 20 cliques com debounce. |
| PIR HC-SR501 e obstáculo infravermelho | Confirmar variante, tensão de alimentação e de saída. Medir saída antes de conectar ao ESP32. Depois observar transição em teste isolado. Fora do MVP. |
| LDR e potenciômetro de 10 kΩ | Confirmar se o LDR é componente ou módulo. Testar resistências sem alimentação. Para leitura futura, projetar divisor limitado a 3,3 V e avaliar ADC1 e faixa útil. Fora do MVP. |
| DHT11 | Identificar módulo ou sensor avulso, pinout, alimentação, nível e pull-up de dados. Planejar leitura isolada em bancada. Fora do MVP. |
| Relé de dois canais, 5 V | Guardar separado. Nenhum teste elétrico planejado no MVP, nem uso em rede elétrica. |
| Resistores 220 Ω, 1 kΩ e 10 kΩ | Confirmar valor pelo código de cores e, se disponível, multímetro antes da montagem. |
| Jumpers macho–macho, macho–fêmea e fêmea–fêmea | Escolher pelo tipo de terminal. Conferir continuidade, integridade e ausência de fios soltos. |

## Primeiros conceitos e limites

Na maioria das protoboards, cada bloco de cinco furos de uma fileira fica interligado de um lado da fenda central. A fenda isola os lados. Os trilhos laterais percorrem o comprimento e podem estar interrompidos no meio. Confira com multímetro em continuidade com o circuito desenergizado. As cores impressas são referência visual.

Alimentar a placa por Micro USB durante a bancada, inicialmente só a placa, sem alimentação externa simultânea. GND é a referência do circuito. `3V3` é alimentação regulada, sujeito ao orçamento do regulador. Pinos marcados `VIN`, `5V` ou `VUSB` têm comportamento dependente da placa. GPIOs são de sinal com lógica de 3,3 V no ESP32 clássico. Não aplicar 5 V a GPIO ou ao barramento I²C. Confirmar nível de saída, pull-ups, corrente, terra comum e alimentação pela ficha de cada módulo antes de ligar. A disponibilidade de um trilho USB de 5 V não altera os limites do GPIO.

Desconectar o USB antes de reposicionar jumpers, conferir curto entre alimentação e GND e energizar um circuito por vez. Ao medir resistência/continuidade, mantenha a placa sem energia. Se houver calor anormal, cheiro ou USB instável, desconectar e revisar com assistência. Nunca usar GPIO como fonte para buzzer ou módulo desconhecido. Um LED discreto precisa de resistor em série, calculado por `I = (3,3 V − Vf) / R` e conferido com a faixa segura da placa e do LED. Comparar 1 kΩ e 220 Ω a partir de `Vf` e corrente alvo, começando pela corrente mais baixa viável. Se a identificação de um componente ou medição de nível ficar sem evidência, adiar esse componente.

## Proposta condicional de GPIOs

A tabela se aplica a um **ESP32 clássico** com os pinos disponíveis e sem conflitos na placa confirmada. É numeração GPIO, não posição física do conector. As escolhas devem ser revisadas com a documentação do módulo real.

| Função | Candidato | Condição |
| --- | --- | --- |
| LED discreto inicial | GPIO25 | Saída livre, corrente conservadora com resistor calculado. |
| Botão reconhecer | GPIO27 | Entrada e pull-up verificados, botão ao nível baixo quando acionado, debounce. Confirmar geometria dos contatos. |
| OLED I²C opcional | GPIO21 SDA, GPIO22 SCL | Confirmar identificação de SCK no módulo, pull-ups a 3,3 V e tensão permitida em VCC. |
| RGB posterior | GPIO16, GPIO17, GPIO18 | Verificar pinos disponíveis e livres; GPIO16/17 podem estar reservados em variantes com flash ou PSRAM. Confirmar polaridade e um resistor por canal. |
| Buzzer opcional | GPIO26 | Saída lógica/PWM para estágio adequado e testado. |
| Entradas analógicas futuras | GPIO32 ou GPIO33 | Revisar esquema e ADC1. Evitar ADC2 com Wi-Fi se houver restrição da variante. |

Preservar GPIO1/3 para UART do diagnóstico e gravação. Evitar GPIO6–11 conectados à flash, GPIO0/2/5/12/15 sensíveis no boot e GPIO34–39 em saídas ou em entradas que dependam de pull interno. Confirmar qualquer restrição adicional no módulo real. [Espressif, GPIO](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html) · [Datasheet do ESP32 clássico](https://documentation.espressif.com/esp32_datasheet_en.pdf)

## Sequência de montagem futura

1. Conferir a documentação, a placa, o cabo e as ferramentas. Testar serial e firmware mínimo com a placa sozinha pelo [guia Windows](windows.md).
2. Verificar protoboard e espaço. Com USB removido, adicionar somente LED discreto verificado e resistor. Testar blink e padrão de erro conhecido.
3. Adicionar botão confirmado. Repetir testes do LED, apertar e soltar 20 vezes, reiniciar e verificar que o alerta pode ser reconhecido pelo botão.
4. Testar perda de Wi-Fi e recuperação primeiro com saída LED/serial. Com backend da Etapa 02 disponível, testar broker e sincronização. A prova local da Etapa 01 usa eventos fictícios.
5. Em paralelo, providenciar solda e identificar o OLED. Adicionar somente após as verificações do inventário e repetir os fluxos com e sem display. Buzzer/RGB vêm após identificação e validação isoladas. Sensores permanecem opcionais.

Guardar revisão do firmware, identificação da placa, configuração de teste, fotos e observações sanitizadas. O OLED pode permanecer indisponível ao longo do MVP.
