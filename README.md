# 🧪 Jira para QA: Estratégia de Testes & Gestão de Defeitos

Bem-vindo ao meu repositório de portfólio! Aqui eu documento como configuro e utilizo o Jira no meu dia a dia como **QA Engineer / Analista de Testes** para garantir a máxima qualidade de software, rastreabilidade e eficiência na correção de bugs.

---

## 🏗️ 1. O Fluxo de Trabalho (Workflow) Orientado a QA

O Jira padrão não atende à esteira de testes ideal. Por isso, configurei o projeto piloto com foco em gargalos de qualidade. 

### Meu Board Kanban:
`[Backlog]` ➔ `[To Do]` ➔ `[In Progress]` ➔ `[Ready for QA]` ➔ `[In Testing]` ➔ `[Done]`

*   **Ready for QA:** Indica que o desenvolvedor terminou a feature, o código passou por Code Review e o deploy foi feito no ambiente de Staging/Homologação.
*   **In Testing:** O item está sob minha responsabilidade direta. Aqui realizo testes exploratórios, funcionais e validação de automação.

---

## 🐛 2. Padrão de Reporte de Bugs (Bug Report Template)

Para evitar o vaivém de informações com os desenvolvedores ("Na minha máquina funciona"), eu exijo e aplico o seguinte padrão para a criação de qualquer **Bug** no Jira:

*   **Resumo (Título):** `[Módulo] Descrição clara e concisa do erro` (Ex: `[Checkout] Erro 500 ao tentar pagar com cartão de crédito internacional`)
*   **Ambiente:** Staging / Android 13 / Chrome v120
*   **Pré-condições:** Usuário precisa estar logado e ter um produto no carrinho.
*   **Passo a Passo para Reproduzir:**
    1. Acessar a tela de carrinho.
    2. Clicar em "Finalizar Compra".
    3. Selecionar a aba "Cartão Internacional".
    4. Clicar em "Pagar".
*   **Resultado Esperado:** Compra processada com sucesso ou mensagem amigável de erro de operadora.
*   **Resultado Atual:** A tela trava com um loading infinito e o console exibe `Error 500 (Internal Server Error)`.
*   **Evidências:** (Prints de tela, logs do console ou vídeo anexado).

---

## 🤖 3. Automações de QA que eu utilizo

Para focar no que realmente importa (testar), eu configuro as seguintes regras automáticas no Jira:

| Gatilho (Trigger) | Condição | Ação (Action) |
| :--- | :--- | :--- |
| Quando um Bug é movido para `Done` | O Bug possui um link para uma `User Story` | Adicionar um comentário na Story mãe avisando: *"Bug impeditivo X foi corrigido e testado em homologação."* |
| Quando um card entra em `Ready for QA` | Nenhuma | Atribuir o card automaticamente para mim (ou para a fila de triagem do time de QA). |
| Quando um desenvolvedor reabre um item (Mover de `Ready for QA` de volta para `In Progress`) | O card não passou nos testes | Forçar o preenchimento do campo obrigatório: **"Motivo da Falha do Teste"**. |

---

## 📊 4. Métricas de Qualidade extraídas do Jira

Utilizo os painéis (Dashboards) do Jira para acompanhar a saúde do projeto através de:
*   **Gargalo de QA:** Tempo médio que um card passa na coluna `Ready for QA` aguardando validação.
*   **Taxa de Rejeição (Reopen Rate):** Quantos cards voltam de QA para desenvolvimento (indica problemas na qualidade do código entregue pelo time).
*   **Densidade de Bugs por Componente:** Gráfico de pizza mostrando quais partes do sistema mais quebram.

---
*Mantido por [JARDEL ALVES]. Vamos conversar no [LinkedIn](www.linkedin.com/in/jardel-alves-998371165).*
