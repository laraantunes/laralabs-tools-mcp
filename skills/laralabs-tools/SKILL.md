---
name: laralabs-tools
description: Boas práticas para gerenciar listas, grupos, tarefas e itens no Lizta e cadernos/notas no Notya através do servidor MCP remoto do Laralabs Tools.
---

# Laralabs Tools (Lizta & Notya)

Use as ferramentas do servidor MCP `laralabs-tools` para ler e gerenciar dados do usuário no **Lizta** e no **Notya**.

## Boas práticas no Lizta
- **Sempre descubra os UUIDs antes de criar ou editar:** chame `lizta_list_lists` (ou `lizta_list_groups`) primeiro quando o usuário mencionar uma lista/grupo pelo nome.
- **Respeite os tipos de lista:** ao criar listas com `lizta_create_list`, escolha o `type` adequado (`default`, `checklist`, `routine`, `shopping`, `bills`, `watch`, `reviews`, `events`).
- **Campos específicos por tipo:**
  - Compras (`shopping`): use `quantity` e `value` quando informados.
  - Assistir (`watch`) e Avaliações (`reviews`): use `link_url` e `stars` (1 a 5).
  - Eventos (`events`): use `due_date`, `start_time`, `end_time` e `location`.
- **Concluir/desmarcar:** prefira `lizta_toggle_task` e `lizta_toggle_checklist_item`.

## Boas práticas no Notya
- **Sempre liste antes de assumir IDs:** use `notya_list_notebooks` e `notya_list_notes` (com `search` ou `notebook_id`) para encontrar cadernos e notas.
- **Adicionar sem sobrescrever:** para acrescentar informações a uma nota existente, use `notya_update_note` com `append_content` em vez de sobrescrever `content`.
- **Editar conteúdo completo:** antes de enviar `content` em `notya_update_note`, leia a nota com `notya_get_note` para não perder nada.
- **Arquivamento:** nenhuma ferramenta exclui itens permanentemente; quando o usuário pedir para remover/arquivar, use `is_archived: true`.
