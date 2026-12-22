# Experiência do usuário

## Dashboard da Etapa 04

| Área | Conteúdo essencial |
| --- | --- |
| Visão geral | Estado dos dispositivos, itens urgentes ativos, último evento e horário da observação. |
| Feed | Tipo, prioridade, alias, tempo de origem e tempo observado. Filtros por projeto, estado e período. |
| Dispositivos | Online, offline, presença desconhecida ou degradada, última comunicação, firmware e ações autorizadas de gerenciamento. |
| Integrações | Projetos e fontes autorizados, status do último aceite, problemas de configuração e instruções de recuperação. |
| Configurações | Alias, vínculo de projeto, política de som/prioridade, modo silencioso e confirmação de ações de revogação. |
| Histórico | Linha do tempo de aceite, broker, receipt de aplicação, reconhecimento humano e expiração. |

Usar grade simples, tipografia de interface legível, azul-marinho em superfícies escuras, branco e preto como base e azul-royal em ações selecionadas. Verde, âmbar e vermelho reservados a estados, com texto e ícone. Evitar hero, cartões repetidos, gradientes decorativos, badges redundantes e excesso de componentes. Prever estados vazio, carregando, falha, desconectado e dados defasados. Navegação adaptada a largura, foco visível, teclado e meta de contraste WCAG 2.2 AA. Usar textos curtos em campos que levam a ação. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## Interface física

Sem OLED, padrões luminosos documentados distinguem operação, offline, alerta e reconhecimento local. Inicialmente um LED externo validado pode usar pulsos simples, com serial de diagnóstico para bancada. Um toque curto reconhece o alerta mostrado. Configurar som opcional e desligado por padrão; estudar toque longo para modo silencioso na Etapa 04, com feedback distinto e debounce. Preservar o modo silencioso entre reinícios quando habilitado. Com OLED, mostrar ícone/estado da rede, alias, mensagem curta e quantidade pendente. Alternância de projeto e navegação usam ações explícitas, com rótulos consistentes entre simulador e dashboard. Truncar textos por espaço e privacidade. Expor sincronização pendente sem chamar o alerta de reconhecido no dashboard até o servidor gravar o ACK.
