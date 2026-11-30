# API Verifier

App desktop em Rust (egui) que valida se modelos de AI de vários providers estão **realmente funcionando** com a sua chave — não só constando na lista de `/models`.

## Providers suportados
- NVIDIA NIM
- OpenRouter
- OpenAI
- Anthropic
- Qualquer endpoint OpenAI-compatível (base URL + chave)

## Flow
1. Selecione o provider.
2. Introduza a API key (modelos só carregam depois).
3. Carregar modelos (`GET /models`).
4. Selecione quais testar (checkboxes + "selecionar todos").
5. Validar (probe com `max_tokens: 1`, concorrência configurável).
6. Veja a tabela: modelo | status | latência | erro.
7. Histórico de runs em SQLite + alertas desktop em mudanças de status.
8. Exporte CSV/JSON.

## Build
```powershell
cargo build --release
```
Binário em `target\release\api_verifier.exe`.

## DB
`%APPDATA%\ApiVerifier\data.db`.

## Documentação
A documentação do projeto é mantida localmente num vault Obsidian (fora deste repositório). Consulte o plano e o roadmap no vault para detalhes de implementação.