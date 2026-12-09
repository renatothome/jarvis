# 🏠 Home Assistant

> Manual da casa em linguagem humana. O Jarvis consulta isto antes de mexer em qualquer coisa.
> Levantamento inicial feito pelo Jarvis em 2026-11-25 (só leitura).

## Sistema
- Home Assistant **2026.11.2** num Raspberry Pi, local "Cidade Viva", fuso America/Sao_Paulo
- Zigbee2MQTT, Mosquitto, Music Assistant, AppDaemon, UniFi
- ⚠️ **Alerta crítico de subtensão no Raspberry Pi desde 20/11/2026** — trocar a fonte por uma oficial

## Cômodos
Sala · Cozinha · Suíte Casal · Lavabo · Quarto Meninos · Quarto Catarina · Varanda · Área de Serviço · Escritório

## Pessoas e presença
- `person.renato_thome_dias_lucente`, Luana, Marli
- Presença via iPhone, Apple Watch e carro (Tiggo 8)

## Como falar com o Renato pela casa
| Canal | Como | Quando usar |
|---|---|---|
| Notificação iPhone | ação `notify.mobile_app_iphone_de_renato` (urgente: `interruption-level: time-sensitive`) | Lembretes, briefing |
| Tablet da parede | `notify.sm_x200` (Fully Kiosk) | Avisos para a casa |
| Luz do escritório | `light.escritorio_luz_do_escritorio`, `light.escritorio_led_do_escritorio` | ⚠️ São relé: **não piscar** (2026-12-01) |
| Voz | Assist / agente `conversation.claude_conversation` ("Jarvis") | Conversa |

## Agente de voz "Jarvis" (conversation.claude_conversation)
- Integração Claude (Anthropic) no HA, modelo `claude-haiku-5-5`, busca na web ligada.
- Instruções atualizadas em 2026-11-25 com as mesmas regras do CLAUDE.md: TDAH (uma coisa por vez, máx. 3,
  primeiro passo de 5 min, zero culpa, tempo visível), anotar → `todo.inbox`, compras → `todo.shopping_list`,
  confirmar antes de ar/TV/aspirador/câmeras/alarme, nunca envolver a Luana, não usar TV/Bose para avisos,
  regras de alimentação. Sabe data e hora atuais.
- Voz do Assist (pipeline "Jarvis", Nabu Casa): **AntonioNeural** desde 2026-12-09 (antes NicolauNeural, que soava robótica).
  Alternativas: DonatoNeural, HumbertoNeural, ThalitaMultilingualNeural. No Apple Watch quem fala é a voz do sistema da Apple, não esta.
- 2026-12-09: instruções do agente ganharam a seção **"Jeito de falar"**: no máximo 2 frases, tom de conversa,
  números por extenso ("às três da tarde"), sem símbolos, sem "posso ajudar em mais algo?".
- 2026-12-09: `weather.forecast_home` exposto ao Assist (apelidos "tempo", "previsão do tempo"). O agente vê o tempo
  **atual**; a previsão vem do `script.jarvis_previsao_do_tempo` (criado e exposto ao Assist em 2026-12-09):
  devolve 24 h hora a hora + 3 dias, em português. Testado: "vai chover hoje à tarde?" ✅
- No PC, o microfone do Assist só funciona pelo endereço HTTPS da Nabu Casa (o local `http://192.168.1.237:8123` é bloqueado pelo navegador).
- Se mudar alguma regra no CLAUDE.md, atualizar também aqui (Configurações → Dispositivos → Claude → Claude conversation → Reconfigurar).

## 📱 Painel "Jarvis" (dashboard `jarvis-renato`)
- Visível **só para o Renato** (a view tem restrição de usuário). Na barra lateral do app HA: "Jarvis".
- Mostra: resumo do bom-dia (`input_text.jarvis_bom_dia`), tempo, **Hoje** (`todo.hoje`, até 3 prioridades
  com primeiro passo), próximos lembretes (`calendar.lembretes_jarvis`), jantar de hoje, Inbox, compras e
  botão para falar com o Jarvis.
- Atualizado todo dia pelo /bom-dia (rotina na nuvem). Criado em 2026-11-26.
- **Visual novo em 2026-12-09:** tema `Catppuccin Mocha` só nesta view (o tema padrão da casa não mudou),
  relógio com tempo animado (`clock-weather-card`), card do **próximo lembrete com contagem** ("daqui 2h13"),
  recado do bom-dia em destaque, jantar e botão de voz em cards Mushroom, cantos arredondados via card-mod.
  Chips no topo: Hoje / Inbox / Compras / Falar com o Jarvis. Se algo quebrar após atualizar o HA, suspeitar do card-mod primeiro.

## 🖥️ Painel "Echo Show" (dashboard `echo-show`, só o Renato vê) — criado em 2026-12-01
- Aba **Áreas comuns** (Varanda, Sala, Cozinha, Escritório) e aba **Quartos** (Catarina, Meninos, Suíte, Closet).
  Divididas em 4+4 em 2026-12-01 porque 8 câmeras de uma vez ficou lento na Echo Show.
  Câmeras em modo imagem (atualiza a cada ~10 s); tocar numa câmera abre o vídeo ao vivo.
- Aba **Meu dia**: resumo do bom-dia, tempo, `todo.hoje`, lembretes, compras e Inbox.
- Na Echo Show 8: "Alexa, abrir Silk" → endereço do HA + `/echo-show/cameras` → login do Renato → favoritar.
  Endereço que funcionou (testado 2026-12-01): o local `192.168.1.237:8123/echo-show/cameras` (salvo nos favoritos do Silk).
- Câmeras por voz na Alexa não funcionam via HA ("live view not supported"); por isso o caminho é o Silk.

## Listas e agenda no HA
- `todo.hoje` — as 3 prioridades do dia (o /bom-dia renova toda manhã)
- `calendar.lembretes_jarvis` — **qualquer evento aqui vira lembrete em camadas** no início do evento
- `todo.inbox` — **Inbox do Jarvis** (captura por voz). Criada em 2026-11-25.
  - Voz: "anota …", "jarvis anota …", "joga no inbox …" → automação `automation.jarvis_anota_no_inbox_voz`
  - O agente "Jarvis" do HA também entende "anota …" (chama a lista de "Lista do Jarvis")
  - O /capturar (modo esvaziar) copia os itens para o vault e remove do HA
- `todo.shopping_list` — lista de compras
- Calendário: só "Rodízio - suspensões" (falta conectar a agenda pessoal)

## Automações do Jarvis
- `automation.jarvis_anota_no_inbox_voz` — "anota …" → `todo.inbox`
- `script.jarvis_lembrete_em_camadas` — **lembrete em camadas** (usar para tudo que é importante):
  campos `titulo`, `mensagem`, `id` (curto, sem espaço), `repeticoes` (padrão 3), `intervalo_min` (padrão 5).
  1. Notificação urgente no iPhone com botão "OK, vi ✅" (a nova substitui a anterior pela tag)
  2. ~~Luz piscando~~ **DESLIGADO em 2026-12-01** (decisão do Renato): todas as luzes da casa são relé on/off
     (Sonoff/Tasmota) e o pisca-pisca estragou o Sonoff Mini da cozinha (trocado em 2026-11-30).
     Não piscar luz de relé. Aviso visual no futuro: só lâmpada/fita colorida inteligente que **muda de cor**
     (sem clicar relé), e só com a Luana FORA de casa.
  2b. 🔊 **Echo Show 8 do escritório** — ação `notify.alexa_media_escritorio_echo_show` com `data: {type: announce}`
     (Alexa Media Player, ligado em 2026-12-01): comunicado com som + voz + texto na tela, emojis removidos do texto.
     Vale **com ou sem a Luana em casa**. Se falhar, o lembrete segue (continue_on_error).
     ⚠️ Usar **só a Echo Show**. Nunca as Echos da Marli (`echo_dot_marli`) ou do Gabriel (`echo_dot_gabriel`).
  3. Repete até ele tocar em "OK, vi" ou acabar as repetições
  - 🔇 Sem voz por enquanto. **Não usar TV da sala nem caixa Bose para avisos** (decisão do Renato, 2026-11-25).
    Ele vai comprar/definir outro equipamento para voz depois.
  - ⚠️ 2026-12-01: o serviço da Echo mudou de nome (`notify.alexa_media_echo_show` → `notify.alexa_media_escritorio_echo_show`,
    porque a Echo foi para a área Escritório). Corrigido no script e no /bom-dia. Se a voz parar de novo, conferir o nome.
- `script.jarvis_estou_saindo` ("Estou saindo", exposto à Alexa como cena) — rotina da Alexa **"Alexa, estou saindo"** (2026-12-01):
  apaga `light.todas_as_luzes`, desliga os ares ligados, a TV da sala (`media_player.tv_sala_apps`) e para toda música tocando.
  Depois fala na Echo Show quais janelas estão abertas (Catarina, suíte, porta da varanda) e, se tiver alguma, manda push no iPhone.
  **Segurança:** se a Luana estiver em casa, desliga só o escritório (não apaga a casa de quem ficou).
  A fala espera **3 s** (pedido do Renato) e vai como comunicado (announce) — sem a espera a Echo descartava a fala. Testado ✅ 2026-12-01.
- `script.jarvis_vou_trabalhar` ("Vou trabalhar", exposto à Alexa) — rotina **"Alexa, vou trabalhar"** (2026-12-01):
  liga a tomada do **notebook do trabalho** (`switch.t14`, Escritório — o Renato chama de "notebook do trabalho"),
  acende as luzes do escritório e, 3 s depois, fala na Echo Show o resumo do bom-dia de hoje
  (`input_text.jarvis_bom_dia`, sem emojis). Se o bom-dia ainda não chegou, avisa.
  ⚠️ A tomada só liga a energia: o T14 só liga sozinho se a BIOS tiver "ligar ao conectar na energia".
- `automation.jarvis_lembrete_buscar_as_criancas_17h40` — seg–sex 17h40 → chama o lembrete em camadas
  ("🚗 Buscar as crianças", 3 repetições a cada 5 min)

- `automation.jarvis_roupa_terminou_na_maquina` — fim do ciclo da máquina de lavar → lembrete em camadas
  "🧺 A roupa terminou" (4x a cada 15 min). Se terminar entre 22h e 7h, avisa às 7h.
  - Detecção: `sensor.area_de_servico_maquina_de_lavar_running_status` sai de `start` para `end`/`standby`,
    ou para `unavailable` depois de 30+ min (a máquina se desliga ~2 min após terminar).

- `automation.jarvis_comprar_voz_lista_de_compras` — "comprar …"/"acabou o …" → `todo.shopping_list`
- `automation.jarvis_jantar_das_criancas_17h` — seg–sex 17h: sugestão de jantar pela IA → lembrete em camadas
  (detalhes em [[Alimentação]])

## Automações existentes (resumo)
- Apagar luzes sem movimento (por cômodo)
- Casa vazia → apagar tudo (com pergunta no iPhone)
- "Renato não está em casa"
- Botões de cena (corredor, escritório)
- Correções de comando dos ares (Sala, Meninos)

## 🚦 Regras de permissão do Jarvis
**Pode fazer sem perguntar:**
- Ler qualquer estado, histórico, câmera só se pedido
- Ligar/desligar/mudar cor de luzes
- Mandar notificação para o iPhone do Renato
- Adicionar itens em listas de tarefas/compras

**Precisa confirmar antes:**
- Ar-condicionado, TV, aspirador
- Criar, alterar ou apagar automações/scripts
- Avisos no tablet da casa

**Nunca (decisão do Renato, 2026-11-25):**
- Envolver a Luana ou outras pessoas nos lembretes/notificações do Renato

**Nunca:**
- Desbloquear câmeras do tablet, mexer em alarme
- Reiniciar o HA, apagar backups, atualizar sistema
