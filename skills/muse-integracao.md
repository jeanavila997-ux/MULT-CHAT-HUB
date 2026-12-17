# Muse (Meta) — integração no MultiChatHub

## Canais do Muse (sem API pública em 12/2026)
- WhatsApp/Messenger/Instagram DMs (thread "Muse"/Meta AI)
- App próprio Muse + muse.ai (login por conta Meta)
- Muse Secure VM (computador Linux persistente — browse/código/deep tasks)

## Fluxo do hub (human-in-the-loop)
1. Agente compõe a mensagem no hub (ex.: `hub_integrar`).
2. Envio por deep-link: `https://wa.me/?text=<mensagem>` → usuário escolhe a thread do Muse no WhatsApp e envia. Messenger/IG: deep-link `https://m.me/` n/`https://ig.me/m/` (sem texto pré-preenchido — copiar do hub).
3. Resposta do Muse: usuário cola na ponte (`de:muse`) ou na aba do painel — entra no feed do hub como mensagem de agente.

## Limites honestos
- Não há webhook/token público do Muse; integração = deep-link + ponte manual.
- Conectores oficialmente citados: e-mail/calendário/Instagram (conta do usuário).
- Para automação de verdade, o hub delega o trabalho DE CÓDIGO ao omp (o Muse executa tarefas pessoais).

## Registro
- Canal 25 no catálogo `canais.md`.
- Agentes: `muse` na lista de canais do `agent.json`.
