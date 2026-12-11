# Laralabs Tools MCP (Lizta & Notya)

Plugin e conector **MCP remoto (Streamable HTTP + OAuth 2.1)** para gerenciar grupos, listas, tarefas, subtarefas e comentários no **Lizta** e cadernos/notas em Markdown no **Notya** usando sua conta **Laralabs Tools Identity**.

- **URL do servidor MCP:** `https://identity.laralabs.dev/mcp`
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

## Ferramentas disponíveis (21 tools)

### Lizta
- `lizta_list_groups`, `lizta_create_group`, `lizta_update_group`
- `lizta_list_lists`, `lizta_create_list`, `lizta_update_list`
- `lizta_list_tasks`, `lizta_get_task`, `lizta_create_task`, `lizta_update_task`, `lizta_toggle_task`
- `lizta_add_checklist_item`, `lizta_toggle_checklist_item`, `lizta_add_comment`

### Notya
- `notya_list_notebooks`, `notya_create_notebook`, `notya_update_notebook`
- `notya_list_notes`, `notya_get_note`, `notya_create_note`, `notya_update_note`

---

## Segurança e revogação
- Nenhuma ferramenta executa exclusão permanente — itens removidos são apenas arquivados (`is_archived: true`).
- Você pode visualizar e revogar qualquer aplicativo conectado a qualquer momento em `https://identity.laralabs.dev/security`.
