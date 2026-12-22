# Guia de preparação no Windows

Procedimento para a Etapa 01 aprovada. As ações abaixo requerem o proprietário com a placa em mãos.

1. Separar PC, cabo Micro USB de dados, ESP32 sem periféricos e ficha da placa. Instalar VS Code com PlatformIO IDE ou PlatformIO Core pelo guia oficial, usando a versão então aprovada. Validar `pio --version` e fechar monitores seriais concorrentes. [Instalação oficial](https://docs.piolabs.com/core/install)
2. No Gerenciador de Dispositivos, abrir **Portas (COM e LPT)**, comparar a lista antes e depois de conectar e anotar o par driver/porta. Usar `pio device list` como confirmação. A porta observada anteriormente foi COM3 e pode mudar. Se precisar de driver, identificar VID/PID em **Propriedades → Detalhes → IDs de Hardware** e buscar driver no fornecedor correspondente.
3. Com o projeto da Etapa 01 disponível, conferir placa, variante e ambiente PlatformIO. Executar `pio run -e <ambiente-confirmado>` e guardar a saída. Substituir o marcador pelo nome real do ambiente do projeto.
4. Com autorização para gravar, e depois de confirmar se o conteúdo existente precisa ser preservado, executar `pio run -e <ambiente-confirmado> -t upload --upload-port <COM-confirmada>`. Em erro, conferir cabo, driver, porta ocupada e compatibilidade. Se auto-reset falhar e a placa identificada tiver BOOT e EN, seguir a sequência documentada do modelo para entrar no bootloader. Evitar apagar flash como recuperação inicial. [Boot do ESP32](https://docs.espressif.com/projects/esptool/en/latest/esp32/advanced-topics/boot-mode-selection.html)
5. Abrir `pio device monitor --port <COM-confirmada> --baud 115200` se o firmware usar essa taxa. Confirmar a mensagem de inicialização e versão esperadas após dois resets, além dos critérios de blink apenas após o LED ser validado. Upload bem-sucedido e execução observada são evidências diferentes. Fecha-se o monitor antes de nova gravação.

Guarde o hash do Git, versões de ferramentas, configuração de placa e log sanitizado. A compilação no Cloud ou CI pode preceder o teste físico; registrar o mesmo hash ou identificar a revisão usada na bancada.
