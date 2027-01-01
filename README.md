# Laralabs Tools MCP

Plugin e conector **MCP remoto (Streamable HTTP + OAuth 2.1)** para gerenciar toda a suíte **Laralabs Tools** — **Lizta**, **Notya**, **Central**, **Boxes**, **Thoth**, **Desks**, **Crayon** e **Iris** (com E2EE 100% preservada) — usando sua conta **Laralabs Tools Identity**.

- **URL do servidor MCP:** `https://identity.laralabs.dev/mcp`
- **Página oficial:** `https://home.laralabstools.app.br/mcp/`
- **Autenticação:** OAuth 2.1 + PKCE via página de login e consentimento do Laralabs Tools Identity (nenhuma variável `.env` ou chave manual necessária).

---

## Como conectar

### Antigravity

Copie esta pasta para `~/.gemini/config/plugins/laralabs-tools/` (ou instale via Customizations) e faça login quando solicitado.

### Gemini (Web e Mobile)

1. Acesse `gemini.google.com` → **Configurações → Apps conectados → Conectar-se a um servidor MCP**.
2. Informe a URL `https://identity.laralabs.dev/mcp`.
3. Faça login na sua conta Laralabs Tools e clique em **Autorizar**.
4. Após conectado na web, o app sincroniza automaticamente no Gemini mobile.

### Claude (Web, Desktop, Mobile e Claude Code)

- **Claude.ai / Desktop / Mobile:** *Settings → Connectors → Add custom connector* → `https://identity.laralabs.dev/mcp`.
- **Claude Code:**

  ```bash
  claude mcp add --transport http laralabs-tools https://identity.laralabs.dev/mcp
  ```

### Outros clientes MCP (Cursor, VS Code, ChatGPT, etc.)

Adicione como servidor MCP remoto (**Streamable HTTP**) apontando para:

```json
{
  "mcpServers": {
    "laralabs-tools": {
      "url": "https://identity.laralabs.dev/mcp"
    }
  }
}
```

---

## Ferramentas disponíveis

### Lizta

- `lizta_list_groups`, `lizta_create_group`, `lizta_update_group`
- `lizta_list_folders`, `lizta_create_folder`, `lizta_update_folder` (pastas que agrupam os grupos)
- `lizta_list_lists`, `lizta_create_list`, `lizta_update_list`, `lizta_duplicate_list`
- `lizta_list_tasks`, `lizta_get_task`, `lizta_create_task`, `lizta_update_task`, `lizta_toggle_task` (com as informações adicionais do item: tamanho, cor, voltagem etc. em compras e desejos)
- `lizta_add_checklist_item`, `lizta_toggle_checklist_item`, `lizta_add_comment`
- `lizta_add_relation`, `lizta_remove_relation` (relacionamentos entre itens: depende de, bloqueia, relacionada a e duplicada de)
- `lizta_get_attachment`, `lizta_add_attachment` (lê anexos de tarefas/comentários e envia novos arquivos para uma tarefa via texto ou base64, ou anexa um arquivo do Desks Drive)
- `lizta_list_bill_cards` (cartões de crédito de uma lista de contas e a fatura do mês; compras no cartão à vista, parceladas ou mensais via `lizta_create_task`)
- `lizta_list_filters`, `lizta_list_filter_tasks` (filtros salvos e os itens que cada um mostra)
- `lizta_list_sprints`, `lizta_today` (sprints com lista/grupo de origem e resumo do dia/contas a vencer)
- **Finanças:** `lizta_list_finances`, `lizta_get_finance_report` (mês em JSON, CSV ou HTML), `lizta_create_finance`, `lizta_update_finance`, `lizta_add_finance_entries`, `lizta_update_finance_entry`, `lizta_save_finance_account`, `lizta_save_finance_category`, `lizta_save_finance_goal`
- **Painéis:** `lizta_list_panels`, `lizta_get_panel_report` (JSON ou HTML), `lizta_create_panel`, `lizta_update_panel`
- **Agenda:** `lizta_get_agenda` (JSON ou `.ics`), `lizta_create_time_block`, `lizta_update_time_block`, `lizta_list_booking_pages`, `lizta_save_booking_page`
- **Tempo:** `lizta_get_time_report` (JSON, CSV ou HTML), `lizta_add_time_entry`, `lizta_update_time_entry`, `lizta_set_hourly_rate`, `lizta_get_time_clock`, `lizta_control_time_clock`
- **Diário:** `lizta_get_journal`, `lizta_save_journal_day`
- **Cardápio:** `lizta_get_meals`, `lizta_add_meal`, `lizta_update_meal` (refeições da semana, com as receitas do Notya), `lizta_get_meal_ingredients`, `lizta_send_meal_ingredients` (ingredientes somados e enviados para uma lista de compras)

### Notya

- `notya_list_notebooks`, `notya_get_notebook` (com os anexos), `notya_create_notebook`, `notya_update_notebook` (também arquiva e restaura)
- `notya_list_folders`, `notya_create_folder`, `notya_update_folder` (pastas que agrupam os cadernos)
- `notya_list_notes`, `notya_get_note`, `notya_create_note`, `notya_update_note`, `notya_duplicate_note`
- `notya_add_attachment` (anexa a uma nota ou a um caderno um arquivo, um link, um arquivo do Desks Drive ou um conteúdo de outro app, como um mapa do Crayon)
- `notya_import_document` (cria uma nota a partir de um arquivo do Word, Markdown ou texto) e `notya_export_note` (links para baixar em Word ou Markdown e para imprimir)
- `notya_import_recipe` (lê uma receita de um link, vídeo do YouTube ou texto)
- As notas podem ser do tipo Texto, Receita, Reunião, Leitura (com o livro do Thoth), Estudo (com cartões de pergunta e resposta) ou Viagem (com roteiro por dia e reservas), ou ainda Ficha e Sessão de RPG
- `notya_get_rpg_table`, `notya_open_rpg_table`, `notya_close_rpg_table`, `notya_roll_rpg_dice`, `notya_rpg_initiative` (mesa da sessão de RPG: rolagens e iniciativa; o que é só para mestres nunca chega aos jogadores)
- `notya_add_rpg_log` (acrescenta linhas ao registro da sessão)

### Central

- `central_list_categories`, `central_create_category`, `central_update_category`
- `central_list_links`, `central_create_link`, `central_update_link` (também lê os links das categorias compartilhadas com você)
- `central_list_pages`, `central_create_page`, `central_update_page`

### Boxes

- `boxes_list_groups`, `boxes_create_group`, `boxes_update_group`
- `boxes_list_folders`, `boxes_create_folder`, `boxes_update_folder` (pastas que agrupam os grupos)
- `boxes_list_tables`, `boxes_get_table`, `boxes_create_table`, `boxes_update_table`, `boxes_duplicate_table`
- `boxes_append_rows`, `boxes_update_cells` (os valores entram no formato do tipo da coluna, e um texto com `=` é uma fórmula)
- `boxes_stock_move`, `boxes_stock_to_shopping` (Estoque: entradas e saídas, e o que falta vai para uma lista de compras do Lizta)
- `boxes_add_expense`, `boxes_add_expense_payment` (Divisão de despesas: gastos, saldos e acerto)
- `boxes_add_measurement` (Medições: registra um valor e mostra a evolução e a meta)
- `boxes_save_match` (Campeonato: jogos, placares e classificação)
- `boxes_setup_table_type` (unidade e meta das Medições; opções, critérios e notas do Comparativo; participantes, pontos e jogos do Campeonato)
- `boxes_list_table_sources`, `boxes_create_connected_table`, `boxes_refresh_table` (tabelas com linhas que vêm do Lizta ou do Thoth)
- `boxes_list_forms`, `boxes_get_form`, `boxes_save_form`, `boxes_list_form_responses` (formulários públicos: cada resposta vira uma linha da tabela; perguntas com condição, arquivos, confirmação por e-mail e link para corrigir)
- `boxes_list_polls`, `boxes_create_poll`, `boxes_update_poll` (enquetes com a contagem de votos e uma opção aberta, como “Outros”)

### Thoth

- `thoth_list_libraries`, `thoth_create_library`, `thoth_update_library`
- `thoth_list_books`, `thoth_add_book`, `thoth_update_book`, `thoth_update_book_reading`
- `thoth_list_showcases`, `thoth_create_showcase`, `thoth_update_showcase`, `thoth_duplicate_showcase` (com formato e bracket nos decks de Magic)
- `thoth_list_showcase_items`, `thoth_add_showcase_item`, `thoth_update_showcase_item`

### Desks

- `desks_list_spaces`, `desks_create_space`, `desks_update_space`
- `desks_list_folders`, `desks_create_folder`, `desks_update_folder` (pastas que agrupam os espaços)
- `desks_list_drive_files` (acha arquivos do Desks Drive para anexar no Notya e no Lizta; não lê o conteúdo)
- `desks_add_link` (link na barra lateral de um espaço)
- `desks_list_pages`, `desks_get_page`, `desks_create_page`, `desks_update_page`
- `desks_add_block`, `desks_update_block` (texto, links, itens da suíte e widgets: índice de páginas, sumário, recentes, por tag, citações, destaque, checklist, seções, progresso, contagem regressiva, diagrama, tarefas, eventos, Diário e Cardápio do Lizta, número do Boxes e livros em leitura no Thoth)

### Crayon

- `crayon_list_groups`, `crayon_create_group`, `crayon_update_group`
- `crayon_list_folders`, `crayon_create_folder`, `crayon_update_folder` (pastas que agrupam os grupos)
- `crayon_list_drawings`, `crayon_get_drawing`, `crayon_create_drawing`, `crayon_update_drawing`
- `crayon_add_elements`, `crayon_update_elements` (`mermaid` converte um diagrama em formas; `library` coloca itens da biblioteca)
- `crayon_list_library`
- `crayon_list_furniture_models`, `crayon_create_furniture_model`, `crayon_update_furniture_model`, `crayon_delete_furniture_model` (modelos de móveis da pessoa para as plantas de ambientes)
- Os desenhos podem ser do tipo Quadro Infinito, Protótipo (telas ligadas entre si, para testar clicando), Moodboard (fotos em mosaico e paletas de cores), Apresentação (slides com notas), Mapa de RPG (em quadrados, com peças e névoa) ou Planta de ambientes (cômodos e móveis em medidas reais, com móveis sob medida, compras e visão em 3D)

### Iris (E2EE preservada)

- `iris_unread_summary`, `iris_list_conversations`, `iris_get_group`, `iris_list_contacts`, `iris_get_status`
- `iris_set_dnd`, `iris_mute_conversation`, `iris_update_conversation`, `iris_send_to_my_space`

### Suíte / Identity

- `suite_search` (busca global unificada em Central, Lizta, Notya, Boxes, Thoth, Desks e Crayon)
- `suite_search_guides`, `suite_get_guide` (procura e lê os guias de uso da central de ajuda)
- `suite_today` (painel consolidado "Hoje" com tarefas/contas, links fixados, leituras, não lidas e recentes)
- `suite_list_backlinks` (conexões/referências entre apps da suíte)
- `suite_list_automations`, `suite_create_automation`, `suite_toggle_automation`, `suite_run_automation` (automações agendadas e por evento entre apps)
- `suite_list_notifications`, `suite_create_reminder`, `suite_mark_notifications_read` (Central de Notificações & Lembretes com agendamento futuro e encaminhamento opcional por Web Push, e-mail e Meu Espaço do Iris)

---

## Segurança e revogação

- Nenhuma ferramenta executa exclusão permanente — itens removidos são apenas arquivados (`is_archived: true`). A exceção é fechar a mesa de uma sessão de RPG, que apaga as rolagens e a iniciativa, como no app.
- Nenhuma ferramenta paga contas ou faturas. As notas do Diário só são lidas quando você pede, e uma página de agendamento criada pelo assistente começa fechada.
- Você pode visualizar e revogar qualquer aplicativo conectado a qualquer momento em `https://identity.laralabs.dev/security`.
