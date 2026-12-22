# Firmware e simulador

## Firmware

C++ com o núcleo de comportamento portátil, separado de Arduino, Wi‑Fi, NVS, I²C e GPIO. Portas pequenas de relógio, armazenamento, transporte, entrada e saídas permitem executar regras em teste nativo. A camada Arduino liga as portas e traduz estados para padrões do LED e entradas. Evitar trabalho bloqueante no loop, especialmente reconexão e som. Constrain clocks, filas e buffers antes do parse. Use uma interface OLED opcional que degrade se hardware ausente ou falhar.

```mermaid
stateDiagram-v2
  [*] --> Boot
  Boot --> Offline: configuração carregada
  Offline --> Conectando: backoff terminou
  Conectando --> Sincronizando: Wi-Fi e MQTT ativos
  Sincronizando --> Online: SUBACK e relógio válidos
  Sincronizando --> Offline: perda de sessão
  Conectando --> Offline: tentativa falhou
  Online --> Offline: rede perdida
```

Máquinas de conectividade e apresentação são ortogonais. Enquanto offline, manter alerta local se ainda válido e permitir reconhecer pelo botão. Guardar ACK pendente em escrita durável antes de sinalizar persistência confirmada localmente. Publicar após reinscrição, repetir mesmo `actionId` até `ack_result`. Ao reiniciar, recuperar ACKs pendentes e configurações. Enquanto o relógio não for confiável, segurar novos alertas, inclusive após reboot. NVS guarda somente dados pequenos e de baixa frequência; medir desgaste e limitar fila de ACK. Se não houver capacidade de persistir, sinalizar falha de reconhecimento e manter a possibilidade de novo toque. Reconectar Wi-Fi e MQTT com backoff e jitter, sem prejudicar o botão. Evitar I/O de MQTT QoS > 0 dentro de callbacks de recepção.

Práticas operacionais: validar reconexão sem OLED, teto de memória e latência do loop; versionar dados persistidos; estabelecer política de reset controlado; usar logs seriais com códigos e sem credenciais. A Etapa 01 começa com boot, LED, botão, timers e fixtures. Rede autenticada e ressincronização via broker entram na Etapa 02.

## Simulador virtual

App Vite/React/TypeScript independente do dashboard. A primeira entrada de evento é uma fonte local determinística em memória, sem backend, MQTT público ou credenciais. Tela apresenta OLED virtual com área limitada, LEDs, botão, estado da rede, relógio virtual, fila e histórico de efeitos. Som opcional somente após ação do usuário e desligado por padrão.

- A interface visual aprovada representa a frente do dispositivo de mesa, com OLED legível, LEDs visíveis e botões acionáveis por ponteiro e teclado. Incluir controles de cenários e uma linha do tempo sincronizada com os efeitos no dispositivo. Usar a direção visual profissional do projeto e permitir demonstrações em telas estreitas.
- Selecionar fixtures, ordenar urgência, duplicar, atrasar, perder rede, reiniciar e restabelecer. Permitir LEDs e painel funcional com OLED desligado. Diferenciar ação pendente local e confirmação sincronizada.
- Usar mesmos envelopes, estados, políticas de preempção, revisão, expiração e ACK. Vitest e firmware nativo leem o mesmo catálogo de entradas e saídas esperadas. Os testes comparam efeitos sem exigir C++ dentro do navegador.
- Vetores comuns: alerta normal seguido de falha urgente, retorno do alerta anterior, duplicata sem novo efeito, projeção antiga ignorada, relógio inválido, fila saturada, alerta expirado, reconhecimento offline e ressincronização após reboot. Cada caso fixa relógio, eventos, ações e saída.
- Na Etapa 02, segundo modo de integração com backend/broker por um cliente de teste compatível. No navegador, avaliar adaptador local ou WebSocket restrito a simulador, autenticado e submetido à mesma ACL. Adotar somente se a demonstração conectada justificar a superfície adicional.
- Evidência do simulador cobre semântica, cenários e apresentação. Evidência física cobre COM, gravação, boot, energia, pinagem, comportamento elétrico, ruído, I²C, temporização, Wi‑Fi e reconexão em bancada. A matriz de testes associa ambas ao mesmo caso quando aplicável.

Veja os [contratos v1](../contracts/README.md), o [planejamento de bancada](../hardware/README.md) e as [etapas de teste](roadmap.md).
