# ⚙️ Automated Job Search & Matching Workflow (n8n + Docker)

Projeto prático de automação de processos desenvolvido para eliminar tarefas manuais repetitivas na busca, triagem e organização de oportunidades de emprego.

---

## 🎯 Problema Resolvido
Acompanhar vagas diariamente em diferentes fontes, filtrar oportunidades aderentes e organizar o status de cada candidatura manualmente consome tempo e gera falhas de acompanhamento.

## 🔄 Arquitetura e Lógica do Fluxo (Workflow)

```mermaid
graph LR
    A[Gatilho / Coleta de Alertas] --> B{Filtro & Regras Condicionais}
    B -->|Vaga Aderente| C[Cria Card no Trello]
    B -->|Vaga Aderente| D[Envia Notificação no Gmail]
    B -->|Fora do Perfil| E[Descarta / Ignora]
```

### Etapas implementadas no fluxo:
1. **Ambiente Isolado (Docker):** Execução local do n8n utilizando container Docker para manter o ambiente de automação ativo sob demanda.
2. **Coleta e Gatilho:** Monitoramento de alertas e mensagens recebidas com oportunidades.
3. **Regras de Filtragem (Lógica Condicional):** Validação dos critérios da vaga para separar oportunidades relevantes antes de gerar ações.
4. **Integração com Trello (Gestão Visual):** Criação automática de cards no quadro Kanban para triagem humana (aplicar ou descartar).
5. **Integração com Gmail:** Disparo e organização de notificações para acompanhamento rápido.

---

## 📸 Evidência do Fluxo

*<img width="1476" height="607" alt="Captura de tela 2026-06-22 144031" src="https://github.com/user-attachments/assets/925c8524-0b7d-46e7-8665-7c940c870a49" />*

---

## 🛠️ Ferramentas & Conceitos Aplicados
* **Orquestração & Automação:** n8n (Workflows, Triggers, Nodes condicionais)
* **Ambiente:** Docker (execução local em container)
* **Integrações:** Trello API e Gmail
* **Qualidade & Processos:** Mapeamento de etapas, tratamento de exceções e validação de fluxo de dados
