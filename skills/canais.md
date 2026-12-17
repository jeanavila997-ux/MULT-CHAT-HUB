# Canais do Hub (catálogo mestre — 23 canais)

| # | Canal | Status | Como o hub usa | Ação rápida |
|---|---|---|---|---|
| 1 | **TikTok** | ✅ LIVE | post público + upload Studio (Relay) | painel ♪ / abrir Studio |
| 2 | **Pinterest** | ✅ LIVE | pin publicado (avilamix) + pin-builder | painel 📌 |
| 3 | **GitHub** | ✅ gh CLI 0.6.3 | clone/PR/issues; repo Toolkit clonado | `gh repo view …` |
| 4 | **Ollama** | ✅ :11434 ONLINE (0.40.23) | modelos locais, embeddings | `ollama pull` |
| 5 | **Claude Code** | ✅ 2.1.348 | agente CLI para tarefas de código | `cli_agentes_abrir_claude` |
| 6 | **Codex CLI** | ✅ 0.177.1 | agente OpenAI local | `cli_agentes_abrir_codex` |
| 7 | **Antigravity (agy)** | ✅ instalado (`~\AppData\Local\agy\bin`) | agente Google local | `cli_agentes_abrir_antigravity` |
| 8 | **OpenCode** | ✅ 2.5.1 | agente CLI | `cli_agentes_abrir_opencode` |
| 9 | **omp** | ✅ 19.7.1 | o hub em si | `omp` / `omp -p` |
| 10 | **Gemini app** | ✅ web/Relay (CLI não instalado) | chat/research | abrir app no relay |
| 11 | **Muse (Meta)** | ⏳ parcial | painel ∞ via WhatsApp; instalador Windows atrás de login | painel ∞ |
| 12 | **Meta apps** | ✅ Relay (WhatsApp Web/Messenger) | compartilhar painel/link | `busca_abrir_url` |
| 13 | **Biblioteca Meta** | ✅ Relay | creators (library/metas) | abrir no relay |
| 14 | **YouTube** | ✅ Relay (yt-dlp ausente) | upload/diretos; legenda do painel | abrir studio |
| 15 | **9Router** | ❌ OFFLINE (3005/9233 sem resposta) | gateway local de modelos | iniciar serviço/router |
| 16 | **Amazon** | 🔑 precisa afiliado (associates.amazon.com.br) | geração de links + API PA-API (AccessKey/Secret) | registrar credencial |
| 17 | **Shopee Afiliados** | 🔑 precisa (open.shopee.com app_id/secret) | OAPI OfferList/GM Payouts | registrar credencial |
| 18 | **Copilot 365 Desktop** | ✅ Microsoft.MicrosoftOfficeHub 160.0.4443.21 | app M365 (Word/Outlook IA), Teams notif via MCP | `integracao_teams` |
| 19 | **Canvas (app desktop)** | ⏳ sem APPX/PROCESSO — usar web/Relay | editor/chat de documentos IA | colar link no painel |
| 20 | **Google Drive** | ✅ Relay (Drive Web) | subir painel/prompt; compartilhar link | abrir drive |
| 21 | **Ponte MultiChatHub** | ✅ LIVE | ops ponte_* (chat-geral.jsonl / conteudo-*.md) | `mestre_do_pc_ponte_chat_*` |

Segredo/credenciais: mover para `C:\Users\jeanc\chaves` (fora do OneDrive) — op `mover_segredo_para_chaves`.

| 22 | **Gmail** | ✅ Relay (aba real do usuário) | enviar/receber mail, códigos de login 2FA lidos no relay | abrir mail.google.com |
| 23 | **MULT-CHAT-HUB (app web)** | ✅ https://mult-chat-hub.vercel.app/ (deploy Vercel) | UI central do hub; dados: repo jeanavila997-ux/MULT-CHAT-HUB (branch main = app; hub/data-2026-12-17 = dados sincronizados) | abrir app |
| 24 | **TikTok Creator Academy (pt-BR)** | ✅ docs de features do criador (URL registrada) | base de conhecimento para o hub agendar posts/features | abrir artigo |
