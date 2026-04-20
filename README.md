# 📂 polymarket_external_wallets — índice da pasta

Pasta de trabalho com dados crus e análises destiladas de trades da Polymarket.
Dividida em 2 grupos principais (crypto e geopolítica) + 1 subpasta de arquivos fora desses dois temas.

Coletado em 2026-04-19. Fonte: `data-api.polymarket.com/trades`.

---

## 🎯 Por onde começar

1. Se quiser entender **o que foi encontrado**: leia os dois arquivos com sufixo `_identificacoes_de_padroes_e_explicacoes.md`
2. Se quiser **dados brutos**: abra os `.csv` (os grandes só abrem em pandas/grep, não em Excel)
3. Se quiser **números agregados sem ler texto**: abra os `_deep_stats.json`

Ordem sugerida pra um Claude-brain ou analista novo:
```
1. crypto_identificacoes_de_padroes_e_explicacoes.md        ← padrões em crypto
2. geopolitica_identificacoes_de_padroes_e_explicacoes.md   ← padrões em geopolítica
3. crypto_*.csv + geopolitica_*.csv                          ← raw se precisar
4. *_deep_stats.json                                         ← stats numéricas
```

---

## 🔵 CRYPTO — 2 wallets de traders que automatizam em mercados crypto curtos

| Arquivo | Tamanho | Conteúdo |
|---|---|---|
| `crypto_identificacoes_de_padroes_e_explicacoes.md` | 15K | **Principal.** Resumo dos padrões observados nas 2 wallets. Inclui: distribuição de preço, mix de ativos (BTC/ETH/SOL/XRP), janelas (5m/15m/1h), hedge via trade oposto, ticket escalando com preço. 260 linhas, tom descritivo não-prescritivo. |
| `crypto_purple-lamp-tree.csv` | 1.3M | Raw: 3.500 trades da wallet `0x6fdc68...` (bot viral Claude, ~$143k declarado). ⚠️ bateu offset_cap da API — só tem os últimos ~2 dias de ~43k totais. Colunas: timestamp, proxyWallet, side, price, size, asset, conditionId, outcomeIndex, outcome, title, slug, eventSlug, transactionHash. |
| `crypto_ares_link_wallet.csv` | 41K | Raw: 103 trades da wallet `0x012bcb...` (BTC 5min, tickets grandes $36k+ — perfil market-maker profissional, não retail). Mesmas 13 colunas. |
| `crypto_external_wallets_deep_stats.json` | 5.4K | Stats numéricas extraídas dos 2 CSVs: buckets de preço, split por ativo, split por janela, rotação (trades/market), pares simultâneos <60s, distribuição horária UTC. |

**Achados principais desse grupo:**
- purple-lamp-tree tem ticket escalando com preço ($2 em 0.10 → $61 em 0.99 avg) — assinatura de Kelly
- 280 pares Up+Down em <60s na purple-lamp-tree → ela faz hedge via trade oposto (não SELL)
- ares_link tem 8 fills de $20-36k em markets de 5min (maker passivo a 0.74)
- Ambas operam em 4 ativos: BTC (volume), ETH/SOL/XRP (frequência)

---

## 🟠 GEOPOLÍTICA — 199 mercados Iran/Israel resolvidos em 194 dias

| Arquivo | Tamanho | Conteúdo |
|---|---|---|
| `geopolitica_identificacoes_de_padroes_e_explicacoes.md` | 12K | **Principal.** Resumo dos padrões agregados de mercado: concentração de volume em extremos, edge estrutural pro lado YES apesar de hit rate baixo, decomposição por tema (doom/peace/leader/outro), top 10 wallets por volume, markets assimétricos. |
| `geopolitica_iran_israel_trades.csv` | **321M** | Raw: **760.213 fills** agregados dos 300 markets do slice Iran/Israel, de 142.564 wallets únicas. ⚠️ Não abre no Excel/Numbers (limite de linhas). Use pandas, grep, ou DuckDB: `duckdb -c "SELECT * FROM read_csv_auto('geopolitica_iran_israel_trades.csv') LIMIT 10"`. |
| `geopolitica_iran_israel_pnl.md` | 2.3K | Resumo destilado original do pipeline (fonte dos números canônicos de P&L). Tabela por tema + markets mais assimétricos. Gerado antes do arquivo "identificacoes" que o expande. |
| `geopolitica_deep_stats.json` | 4.6K | Stats agregadas do CSV: total fills/markets, buckets de preço (com volume), trades/market mean/median/max, wallets/market, top 10 wallets por volume. |

**Achados principais desse grupo:**
- **88% do volume ($156M de $178M) em preço ≥0.90** — mercado funciona como seguro (big money vende probabilidade residual comprando NO caro)
- YES buyers +5.26% vs NO buyers -1.42% — edge pra YES apesar de só 27% dos markets resolverem YES (cauda-pesada)
- Tema **doom** tem maior edge (+7.55% YES) e é o maior volume ($101M em NO)
- 142.564 wallets únicas; top 10 fez $33.5M (19% do volume)
- Markets de "strikes Iran" (Feb 13-26) tiveram volume massivamente assimétrico em NO → NO ganhou (eventos não aconteceram) mas pagou pouco

---

## ⚪ _outros_weather/ — subpasta com o que não se encaixa em crypto nem geopolítica

Conteúdo fora do escopo dos 2 grupos principais. Mantido por referência, não usado nas análises de padrões.

| Arquivo | Tamanho | Conteúdo |
|---|---|---|
| `_outros_weather/wegotit2green.csv` | 569K | Raw: 1.274 trades da wallet `0xb1f8aa...` (trader especializado em previsão de temperatura: London 57%, NYC, Dallas, Ankara, Seoul). Padrão: compra NO caro em thresholds improváveis + YES barato no threshold "certo". |
| `_outros_weather/external_wallets.md` | 7.7K | Mini-perfis originais das 3 wallets externas (incluindo weather). Redação inicial antes da separação por tema. |
| `_outros_weather/external_wallets_metrics.json` | 1.6K | Métricas estruturadas das 3 wallets externas (incluindo weather). |

---

## 📋 Legenda de colunas dos CSVs raw

Todos os `.csv` seguem o mesmo schema de 13 colunas da data-api Polymarket:

| Coluna | Tipo | Descrição |
|---|---|---|
| `timestamp` | int unix | Segundos UTC desde epoch |
| `proxyWallet` | hex | Wallet do trader (é a proxy Gnosis; não é a EOA) |
| `side` | str | "BUY" ou "SELL" |
| `price` | float 0-1 | Preço pago/recebido por share (0-1, binário) |
| `size` | float | Quantidade de shares |
| `asset` | bigint | Token ID do outcome específico (YES ou NO) |
| `conditionId` | hex | Identificador do market no CLOB |
| `outcomeIndex` | 0/1 | 0 = YES/Up, 1 = NO/Down |
| `outcome` | str | Label legível ("Yes", "No", "Up", "Down") |
| `title` | str | Pergunta do market |
| `slug` | str | URL slug do market |
| `eventSlug` | str | URL slug do evento pai (múltiplos markets podem estar no mesmo event) |
| `transactionHash` | hex | TX hash no Polygon |

**Como calcular USD de um trade:** `usd = price * size`.
**Como calcular P&L se o market resolveu:**
- BUY YES + YES won: pnl = (1 - price) * size
- BUY YES + NO won: pnl = -price * size
- Idem para BUY NO com sinais invertidos
- SELLs são unwinds — tratar com cuidado (não é nova exposição).

---

## 🔄 Como reproduzir ou atualizar esses dados

Scripts ficam em `~/polymarket-analysis/bot/`:

```bash
# Fetch de uma wallet externa nova:
python3 -m bot.fetch_external_wallet 0xabc...

# Stats crypto:
python3 -m bot.analyze_wallet_patterns_deep

# Stats geopolítica:
python3 -m bot.analyze_geopolitica_deep

# Pipeline completo (recoleta 2.47M trades em ~1h):
# 1. bot/build_market_map.py
# 2. bot/filter_market_map.py --top-btc 500 --top-political 800 --top-ii 300
# 3. bot/data_api_fetch.py
# 4. bot/process_fresh_slices.py
```

---

## ⚠️ Caveats gerais

- Resolução de markets feita heuristicamente via `last_price ≥0.95` ou `≤0.05` — pode errar em markets multi-outcome ou ambíguos.
- P&L não desconta fees da Polymarket (0-2% taker/maker).
- API data-api tem hard cap em `offset=3.500` por market/wallet — históricos grandes ficam truncados.
- Períodos coletados: crypto = últimos ~2 dias; geopolítica = 2025-10-07 a 2026-04-19 (194 dias).
- Classificação de tema em geopolítica é via regex no título — casos borderline podem ficar em "outro".
