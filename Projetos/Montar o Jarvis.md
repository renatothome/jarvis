# Montar o Jarvis

- **Status:** ativo
- **Área:** Casa / Produtividade
- **Por que importa:** ter um apoio externo para planejamento (TDAH) que lembra das coisas por mim
- **Prazo:** sem pressa — uma fase por vez

## Próximo passo (só um)
- [ ] Lembrete visual: comprar UMA lâmpada/fita colorida Zigbee para o escritório que muda de cor no lembrete
  (as luzes atuais são relé — pisca-pisca desligado em 2026-12-01 porque estragou o Sonoff da cozinha)

## Depois
- [ ] (depois, quando o Renato quiser) Comunicados da Catarina (Layers) automáticos — **confirmado em 2026-11-30 que o
  e-mail NÃO funciona** (comunicado de 27/11 não chegou no Gmail). Fazer o plano B = robô no AppDaemon do HA que entra no Layers todo dia com o login do
  Renato (guardado por ELE nos secrets do HA) e joga comunicados novos na notificação/`todo.inbox`. Renato NÃO quer nada manual.
- [ ] (quando o Renato quiser) Ler os comunicados antigos da Catarina no Layers/Sophia: abrir id.layers.digital no
  navegador do Claude no Dell, Renato faz o login, Jarvis lê e atualiza [[Escolas]] + lembretes.
- [x] Voz nos lembretes: **Echo Show 8 no escritório** via Alexa Media Player — testado e funcionando em 2026-12-01 ✅
- [ ] Preencher [[Eu]] (10 minutos, pode ser aos poucos)
- [ ] Trocar a fonte do Raspberry Pi (alerta de subtensão)
- [ ] (pausado) Agenda corporativa Outlook: conector M365 bloqueado pelo TI e publicação de calendário desativada. Se voltar: testar Power Automate, Atalho do iPhone ou mandar print da agenda no /bom-dia

## Notas / histórico
- 2026-11-25: estrutura do vault criada; decidido pasta local + GitHub privado (sem Google Drive).
- 2026-11-25: ✅ Obsidian instalado, ✅ Obsidian Git ativo, ✅ primeiro /bom-dia testado, ✅ Google Agenda conectado (Agenda Principal + Contas Renato).
- 2026-11-25: ✅ Inbox por voz no HA ("anota …") e ✅ Atalho "Jarvis anota" no iPhone testado.
- 2026-11-25: ✅ /bom-dia agendado (seg–sex 07:30) e ✅ lembrete de buscar as crianças (seg–sex 17h40, iPhone + LED do escritório).
- 2026-11-25: ✅ /bom-dia movido para rotina na NUVEM (seg–sex 08:15, sem depender de PC ligado). Testado: notificação chegou no iPhone e a nota foi salva no GitHub. Tarefa local no G15 pausada.
- 2026-11-25: ✅ Lembrete em camadas (script no HA): notificação com "OK, vi" + luz no cômodo com movimento + repetição. Lembrete das crianças usa ele. Voz pendente.
- 2026-11-25: ✅ /bom-dia dispara lembrete em camadas para contas que vencem hoje/amanhã (4x a cada 15 min). Primeiro caso real: Conta de Energia (vence 28/11) → lembrete em 27/11.
- 2026-11-25: ✅ Aviso "🧺 A roupa terminou" (máquina de lavar → lembrete em camadas; de madrugada espera até 7h). Ainda não testado com ciclo real.
- 2026-11-25: ✅ Compras por voz ("comprar …") e ✅ lembrete do jantar das 17h com sugestão da IA (sem glúten/açúcar/gordura, sem repetir).
- 2026-11-25: ✅ Agente de voz "Jarvis" do HA com as regras do TDAH e da casa (testado: "estou travado para pagar as contas").
