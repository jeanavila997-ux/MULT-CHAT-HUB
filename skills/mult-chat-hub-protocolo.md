# Protocolo do MULT-CHAT-HUB (app web · mult-chat-hub.vercel.app)

## Comandos lógicos (em texto para os agentes do app)
- `/criar_tarefa "Título" "Descrição" "Prazo"` — cria task
- `/concluir_tarefa "ID"` · `/remover_tarefa "ID"`
- `/analisar_dados {"key":"value"} "Categoria"` — JSON no cache
- `/limpar_dados` — zera analytics temporários
- `/gerar_relatorio "Conteúdo" "Formato"`

## Tools via `/use_tool nome {"args":...}` (Express + Ollama local no backend do app)
`get_current_time` · `calculate_math` · `store_memory` · `retrieve_memory` · `github_list_repos` · `github_create_issue`

## Quantum Analytical Engine (client-side, sem backend)
`analyze_descriptive` · `analyze_predictive` (target_column obrigatório) · `detect_anomalies` (|z|>2,5) · `optimize_linear` · `recommend_stack` — dataset via `dataCache[arquivo]`.

## Gateway externo (NullClaw)
Webhook com `Authorization: Bearer <TOKEN de pareamento>`, payload `{"message","history":[],"agent_id":""}`.

## Como o HUB ponteia
- Pedidos do app: traduzir `/use_tool` ↔ op da whitelista do Mestre (ex.: `store_memory` → `memory_remember`).
- Saída do omp → publicar na ponte (`ponte_chat_publicar`, `de=hub`), para aparecer no feed do app.
- Analítica (dados grandes) → rodar no omp (determinístico) e devolver resultado JSON na ponte.
- Gateway NullClaw → ponte também aceita mensagens com `de:nullclaw` quando o token de pareamento existir.
