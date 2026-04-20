# Wallets externas pra análise

Lugar reservado pra receber wallets de terceiros (amigos, projetos públicos,
traders conhecidos, etc.) que vou analisar com a mesma metodologia das top 50
whales.

## O que faço quando você me manda uma wallet

1. **Pulo todos os trades** da wallet via `data-api.polymarket.com/trades?user=<wallet>&limit=500&offset=N`
2. **Salvo o CSV raw completo** em `bot/ledger/fresh_fills/external_wallets/<0xabc...>.csv`
   com as mesmas colunas do nosso dataset (timestamp, proxyWallet, side, price, size,
   asset, conditionId, outcomeIndex, outcome, title, slug, eventSlug, transactionHash)
3. **Calculo métricas comparáveis**: hit rate, P&L realizado, categoria
4. **Escrevo mini-perfil** logo abaixo neste arquivo pra ter tudo num lugar só
5. **Mantenho o raw no disco** pra reanálise futura (ex: quando você quiser
   olhar um mercado específico, filtrar por período, etc.)

## Como me mandar

Só colar o endereço `0xABC...XYZ` + contexto curto (quem é, onde achou, o
que o cara diz que faz). Se tiver múltiplas, mande junto que eu puxo
todas em sequência.

## Wallets recebidas

### Rodada 1 — 2026-04-19 (3 wallets de traders que automatizam com Claude / bots públicos)

Coletado via `bot/fetch_external_wallet.py` (paginação data-api até empty ou offset_cap=3500).
Análise via `bot/analyze_external_wallets.py` (resolução por last_price do CLOB, P&L só em BUYs).

Caveats gerais desta rodada:
- purple-lamp-tree bateu **offset_cap=3500** → só temos os ~2 dias mais recentes (declarado: 43.788 trades históricos)
- wegotit2green: só 6/351 markets resolvidos porque muitos weather diários ainda estão abertos / com preço vivo no CLOB (threshold 0.05/0.95 não dispara)
- 0x012bcb: apenas 2 dias de atividade, zero mercados resolvidos no período

#### `0x012bcb8547ad3571b7e55b36636701faf36eb91e` — ares.pro link (wallet separada do wegotit2green)
- Origem: perfil ares.pro linkado junto com wegotit2green
- Tese declarada: trades BTC (tipo ladder) — 100% do volume em mercados crypto
- Período analisado: 2026-04-16 → 2026-04-17 (2 dias)
- N trades total: 103 (103 BUY / 0 SELL)
- Volume BUY USD: $228.157 (avg trade **$2.215**)
- Markets únicos: 35
- Bets resolvidos: 0 (período curto, nenhum fechou ainda)
- Hit rate: n/a
- P&L realizado: n/a (aguardando resolução)
- Categoria: **mid-size** (avg $2.2k)
- Slices mais ativos: btc 100%
- Verdict: wallet mais recente, **ticket médio ~27× maior que a purple-lamp-tree** ($2.215 vs $29). Não dá pra validar tese ainda — precisa esperar resoluções BTC ou repuxar em 1-2 semanas. Não é o mesmo padrão da purple-lamp-tree (scalping rápido); aqui parece apostas maiores e mais deliberadas.
- Raw CSV: `bot/ledger/fresh_fills/external_wallets/0x012bcb8547ad3571b7e55b36636701faf36eb91e.csv`

#### `0x6fdc687773d4ba8753ea406f4eb2a403051a953f` — purple-lamp-tree (BTC Up/Down 15-min, Claude bot viral)
- Origem: viral Twitter ("$143K em 43.788 trades com Claude + Kelly criterion", janelas 15min BTC)
- Tese declarada: scalping em mercados "BTC Up or Down em 15 min" com sizing Kelly
- Período analisado (capturado): 2026-04-17 → 2026-04-19 (somente ~2 dias recentes — offset_cap cortou histórico)
- N trades total: **3.500** (3.500 BUY / 0 SELL) — bateu offset_cap, histórico real é ~43k
- Volume BUY USD: $101.822 (avg trade **$29**) → bate exatamente com perfil de micro-scalping declarado
- Markets únicos: **1.063** (≈3.3 trades por market → rotação altíssima, típico de janelas de 15min)
- Bets resolvidos: 145 (79W / 66L)
- Hit rate: **54.5%** (edge de ~+4.5pp sobre coin-flip — consistente com bot que opera só em *spots* com probabilidade ligeiramente desalinhada)
- P&L realizado: **$+779 (+0.77%)** sobre volume em 2 dias
- Categoria: **bot-scalper** (pelo perfil — categoria automática saiu "retail+" só porque 3.500 < threshold 5k; extrapolando os 43k trades totais, é bot-scalper claramente)
- Slices mais ativos: btc 85% | outro 15%
- Verdict: **tese bate**. Perfil de trade (avg $29, 1.063 markets em 2 dias, zero SELL, 54.5% hit em 145 resolved) é exatamente o que se esperaria de um bot de janela curta com edge pequeno mas estatístico. **Extrapolação grosseira**: $779/2d = $390/dia → $142k/365d ≈ bate com o declarado $143k (mas o declarado provavelmente é sobre período mais longo; ratio é realista).
- **Lição pro Claude-brain**: edge de +4.5pp em binários 15min com Kelly é suficiente pra operação lucrativa se (a) fees Polymarket absorvidos, (b) entrada rápida (competição por fill). Volume $30/trade sugere que o sweet spot é baixo pra evitar mover o book.
- Raw CSV: `bot/ledger/fresh_fills/external_wallets/0x6fdc687773d4ba8753ea406f4eb2a403051a953f.csv` (3.500 trades — offset_cap; pra histórico completo precisaria scraper paralelo com filtros temporais)

#### `0xb1f8aa72eeee3316b39716d2d0ae3fdc13aa2734` — wegotit2green (weather trader, kreo.app)
- Origem: perfil kreo.app / ares.pro ($19.950 net profit declarado, 531 predictions, trades $30-$250 em mercados weather)
- Tese declarada: trades de previsão do tempo (temperatura Dallas, NYC, Miami etc.), tickets pequenos
- Período analisado: 2026-02-20 → 2026-04-19 (**~58 dias**)
- N trades total: 1.274 (1.258 BUY / 16 SELL)
- Volume BUY USD: $103.014 (avg trade **$82**) — bate com declarado "$30-$250"
- Markets únicos: **351** (proxy dos "531 predictions" — gap explicável: só os últimos 58 dias)
- Bets resolvidos: 6 (6W / 0L)  ⚠️ resolução travada porque weather diários ficam com preço vivo no CLOB, não chegam a 0.95/0.05
- Hit rate: 100% **dos 6 resolvidos** (amostra minúscula, não é estatisticamente robusto)
- P&L realizado (parcial, só dos 6 resolvidos): $+115 (+0.11%)
- Categoria: **retail+** (1.274 trades, avg $82)
- Slices mais ativos: weather 99% | political 1%
- Verdict: **perfil de ticket e volume bate perfeitamente** com a tese declarada (weather, tickets pequenos, alta frequência, 1 slice). P&L realizado é subestimado pela lógica de resolução (CLOB last_price não dispara pra markets arquivados). Pra validar os $19.950 declarados precisaria resolver via conditionId→outcome oficial (gamma /markets?condition_ids=) ou via prices-history no fim de cada dia. **TODO se quiser validação real**: fetch resolução oficial dos 351 markets.
- Raw CSV: `bot/ledger/fresh_fills/external_wallets/0xb1f8aa72eeee3316b39716d2d0ae3fdc13aa2734.csv`

### Resumo da rodada

| Wallet | Trades | Vol BUY | Avg | Slice | Período | Hit (resolved) | P&L |
|---|---|---|---|---|---|---|---|
| 0x012bcb...91e | 103 | $228k | $2.2k | btc 100% | 2d | n/a | n/a |
| purple-lamp-tree | 3.500* | $102k | $29 | btc 85% | 2d | 54.5% (n=145) | +0.77% |
| wegotit2green | 1.274 | $103k | $82 | weather 99% | 58d | 100% (n=6) | +0.11%† |

\* offset_cap: ~43k trades históricos existem no total.  † subestimado por weather markets abertos no CLOB.

**Comparação com nossas top 50 whales political** (ver `fresh_political_whales.md`): nenhuma dessas 3 wallets entraria no top 50 por volume político — elas operam em nichos (btc-scalp, weather-micro) fora do nosso dataset principal. Apenas purple-lamp-tree sobreporia com `fresh_btc_insights.md` (85% btc).

---

### Template por wallet

```
#### `0xABC...XYZ` — Nome/contexto
- Origem: (twitter @, blog, repo github, etc.)
- Tese declarada: (o que o cara diz que faz)
- Período analisado: YYYY-MM-DD → YYYY-MM-DD
- N trades total: ...
- Volume USD: ...
- Markets únicos: ...
- Hit rate: ...%
- P&L realizado: $... (+X.X%)
- Categoria: whale big-bet / mid-size / bot-scalper / retail+
- Slices mais ativos: crypto_btc X% | political Y% | iran_israel Z% | outro W%
- Verdict: (bate com a tese? é real ou só narrativa?)
- Raw CSV: `bot/ledger/fresh_fills/external_wallets/0xABC...XYZ.csv`
```
