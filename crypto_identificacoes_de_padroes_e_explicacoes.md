# Identificação de Padrões e Explicações — wallets crypto da Polymarket

> **Leitor pretendido:** outro Claude que vai operar o loop de trading real (Claude-brain).
> **Intenção:** descrever o que foi observado nas 2 wallets crypto, explicar a lógica inferida,
> mostrar o que deu certo **e** o que deu errado / ficou ambíguo.
> **NÃO é prescrição.** Nenhuma linha aqui diz "faça X". São observações + hipóteses.
> Cabe a você decidir o que vira input de decisão e o que fica só como contexto.

---

## 0. Contexto de coleta

- Coletado em 2026-04-19 via `data-api.polymarket.com/trades?user=<wallet>`
- 2 wallets de perfis públicos operando em markets crypto da Polymarket
- Ambas operam em binários crypto (Up/Down) com janelas curtas — 5min, 15min, 1h — mas com estilos muito diferentes
- Caveats importantes de dados:
  - `purple-lamp-tree` **bateu offset_cap=3.500** → só temos os últimos ~2 dias; histórico público declarado é ~43.788 trades
  - `ares_link_wallet`: só 2 dias de histórico, apenas 103 trades, zero markets resolvidos ainda — amostra pequena demais para conclusões estatísticas, mas **os fills individuais são grandes o suficiente pra tirar conclusões qualitativas**

---

## 1. `purple-lamp-tree` — bot de janelas crypto curtas

- 3.500 trades em ~2 dias (offset_cap; histórico público é ~43.788)
- Avg **$29**, 1.063 markets únicos → ~3.3 trades por market (rotação altíssima)
- Mix: BTC + ETH + SOL + XRP (4 ativos)
- Janelas: 5min, 15min, 1h

### Padrão observado 1A — "spread amplo de preços de entrada, com modos bimodais"
Olhando os 3.500 trades, os preços se espalham em quase todas as faixas. Não é "só compra em extremos" como pareceu numa primeira leitura.

- **Lógica inferida:** ela **não tem uma única tese**, opera mistura. Em 0.40-0.60 (29% dos trades) faz provavelmente sondagem / market-making passivo. Em 0.90-1.00 (16% + ticket médio 3× maior) faz acumulação em "quase-certo" capturando o último pedaço de probabilidade. Em 0.00-0.10 (7%, ticket minúsculo $2) faz lottery tickets onde se bater paga 10×+.
- **O mais interessante:** o **ticket médio escala monotonicamente com o preço** ($2 em 0.00-0.10 → $29 em 0.40-0.60 → $61 em 0.90-1.00). Isso é assinatura de Kelly criterion ou fixed-fraction sobre confiança implícita — dimensiona mais quando o market já acha que é quase certo.
- **Leitura final:** não é bot monolítico. É um conjunto de estratégias sobrepostas (market-making + direcional + tail), todas rodando no mesmo wallet.

### Padrão observado 1B — "hedge dinâmico em <60s"
3.500 BUY / 0 SELL na superfície parece "deixa resolver". Mas existem **280 pares de trades** no mesmo `conditionId` em ≤60 segundos trocando de lado (Up→Down ou vice-versa).

- **Lógica inferida:** em vez de fazer SELL (que paga spread + taker fee), ela compra o token oposto quando quer hedgear ou inverter posição. Se tem 100 shares YES e quer ficar flat, compra 100 shares NO — os dois payoffs opostos se neutralizam na resolução. Resultado econômico equivalente a SELL, mas pode ser mais barato dependendo do book.
- **Implicação:** o "zero SELL" não significa que ela deixa posição correr. Ela tem exit ativa, só expressa via trade oposto.
- **Hipótese alternativa:** pode ser tentativa de arb quando `P(Up) + P(Down) < 1` (soma das probabilidades dos dois outcomes < 100% = dinheiro grátis se entrar em ambos).

### Padrão observado 1C — "multi-ativo com BTC concentrando capital"
BTC representa 44% das trades mas **68% do volume** ($69k de $101k). Altcoins (ETH/SOL/XRP) somam 56% das trades mas 32% do volume.

- **Lógica inferida:** em BTC há book mais profundo → aguenta ticket maior (avg $46 em BTC). Altcoins são book raso → tickets menores (avg $13-18). Ela respeita a profundidade de cada book.
- **Implicação:** mais oportunidades porque 4 ativos × ~24 janelas/dia = ~96 markets ativos por hora.

### Padrão observado 1D — "todas as janelas, mas 1h é a principal"
- 1h+: 37% dos trades
- 15min: 29%
- 5min: 23%
- Diário+: 11%

- **Lógica inferida:** 1h tem fricção menor (fees/spread menor proporcionalmente a payout possível) e tempo suficiente pra preço reagir a fluxos reais. 5min é mais ruidoso mas ela opera mesmo assim quando tem edge claro.
- **Implicação pra latência de decisão:** se Claude-brain demora minutos pra decidir, 1h e 15min são viáveis. 5min provavelmente não.

### Padrão observado 1E — "quando identifica edge, carrega"
- 1.063 markets únicos, 3.500 trades → 3.29 avg per market
- **Máximo 45 trades num único market** — quando encontra edge, volta várias vezes no mesmo evento
- Isso não é DCA às cegas (custo médio); é re-entrada quando o preço continua offering edge

### Padrão observado 1F — distribuição horária não-uniforme
Picos: 03h UTC (219 trades, = 23h ET), 17-18h UTC (209-218 trades, = 13-14h ET).
Vale: 06h UTC (65 trades, = 02h ET).

- **Interpretação:** não roda 24h uniforme. Pode ser (a) bot com scheduler explícito, (b) bot que só dispara quando detecta condição específica (volume / volatilidade), (c) operador humano intermitente em timezone EUA.

### O que deu certo
- Hit rate 54.5% em 145 bets resolvidos no sample de 2 dias (edge +4.5pp vs coin-flip).
- P&L +$779 (+0.77%) em 2 dias. Extrapolado ≈ $390/dia → $142k/ano, bate com os $143k declarados publicamente.
- Distribuição de ticket por preço mostra disciplina de sizing.

### O que deu errado / ressalvas
- **Só temos os 2 dias mais recentes** (offset_cap). Pode ser que os 2 dias coletados foram atipicamente bons. Histórico completo precisaria ser reconstruído por blockchain indexer (Polygon subgraph) ou scrape paginado com filtros de tempo.
- 54.5% em 145 casos tem IC binomial 95% ≈ [46.3%, 62.4%] — **não podemos afirmar com certeza estatística que o edge é >50%**. Precisa de amostra maior (1.000+ resolvidos).
- Fees da Polymarket (normalmente 0-2% por trade dependendo de maker/taker) não foram descontadas do cálculo de P&L. Net pode ser menor que +0.77%.
- Se ela é bot, há risco de *adverse selection*: outros bots viram o pattern dela e frontrunam. Edge pode estar decaindo e não veríamos isso numa amostra de 2 dias.

---

## 2. `ares_link_wallet` — operador grande em BTC 5min

- 103 trades em 2 dias, avg $2.215 (médio enganoso — ver seção 2.3)
- 100% BTC, janelas de **5 minutos** (`btc-updown-5m-*`)
- Zero markets resolvidos no período (todos ainda expirando)

### Padrão observado 2A — "hedge/arb no mesmo market"
No mesmo `conditionId` (ex: "Bitcoin Up or Down - April 17, 1:35AM-1:40AM ET") ela compra **Up a $503** E **Down a $965** em intervalo de segundos.

- **Lógica inferida:** se `P(Up) + P(Down) < 1` (ambos os outcomes marcando < 0.50 somados), comprar ambos garante payout mínimo. O edge é pequeno, mas livre de risco direcional.
- **Dados:** 8 de 35 markets com ambos os lados (22.9%) + 13 pares em <60s.

### Padrão observado 2B — "lance extremo a preço 0.01"
Tem trade de **$14.502 em "Down" a preço 0.01** num market de 5min.

- **Lógica inferida:** lottery ticket — se o outcome quase-impossível bater, paga 100×. O custo é ~$145. Pode também ser tentativa de pegar fill oportunista deixado por outro bot mal configurado.
- **Não conclusivo** — amostra pequena demais.

### Padrão observado 2C — ela é operador grande, não retail
A classificação inicial "mid-size $2.215 avg" mascara o perfil real. Olhando trades individuais:

| Preço | Size | USD | Lado |
|---|---|---|---|
| 0.74 | 49.064 | **$36.307** | Up |
| 0.74 | 49.064 | **$36.307** | Down |
| 0.74 | 29.438 | $21.784 | Up |
| 0.74 | 28.324 | $20.959 | Down |
| 0.74 | 27.476 | $20.332 | Up |
| 0.74 | 19.626 | $14.523 | Down |
| 0.74 | 17.663 | $13.071 | Down |

- **Observações:**
  - Fills de $36.307 num market de **5 minutos** — book raso dessa janela não aguenta isso sem mover preço.
  - **Preço 0.74 aparece fixo** em 8 dos top-10 trades → assinatura de ordem limit passiva (maker). Ela provavelmente pôs ordem grande a 0.74 e foi *takada* por outros traders, não tomou preço do book.
  - 22.9% dos markets com ambos os lados + concentração em 0.74 + janela 5min + book raso = **market-maker profissional**, não direcional.
- **Alternativa:** pode ser alguém testando capital grande e sendo liquidado. Sem resolução dos markets, não dá pra saber ainda.

### Padrão observado 2D — distribuição de preço
44% em 0.40-0.60, 27% em 0.00-0.30. Reforça tese market-maker: quem faz book em coin-flip fica no meio.

### O que deu certo
- Nada confirmado ainda (zero resolvidos).

### O que deu errado / ressalvas
- Janela de 5min tem fee/spread proporcionalmente enorme vs janela de 15min ou 1h. Se opera em volume, precisa edge muito grande pra sobreviver. Se for market-making puro com hedge perfeito, o edge é estrutural (captura spread do book).
- 103 trades / 2 dias / zero resolvidos = essa wallet precisa ser monitorada por mais tempo antes de conclusões duras.

---

## 3. Estatísticas detalhadas — tabelas

### 3.1 purple-lamp-tree — distribuição de preço de entrada

| Faixa de preço | Trades | % do total | Volume USD | Ticket médio |
|---|---|---|---|---|
| 0.00-0.10 | 234 | 6.7% | $491 | **$2.1** |
| 0.10-0.20 | 345 | 9.9% | $1.893 | $5.5 |
| 0.20-0.30 | 319 | 9.1% | $3.397 | $10.6 |
| 0.30-0.40 | 340 | 9.7% | $5.915 | $17.4 |
| **0.40-0.60** | **1.029** | **29.4%** | **$29.819** | $29.0 |
| 0.60-0.70 | 225 | 6.4% | $7.377 | $32.8 |
| 0.70-0.80 | 257 | 7.3% | $9.705 | $37.8 |
| 0.80-0.90 | 184 | 5.3% | $8.544 | $46.4 |
| **0.90-1.00** | **567** | **16.2%** | **$34.681** | **$61.2** |

### 3.2 purple-lamp-tree — mix de ativos

| Ativo | Trades | % count | Volume USD | % vol | Ticket médio |
|---|---|---|---|---|---|
| BTC | 1.526 | 43.6% | $69.465 | 68.2% | $45.5 |
| ETH | 944 | 27.0% | $17.158 | 16.8% | $18.2 |
| XRP | 549 | 15.7% | $7.278 | 7.1% | $13.3 |
| SOL | 481 | 13.7% | $7.920 | 7.8% | $16.5 |

### 3.3 purple-lamp-tree — mix de janelas

| Janela | Trades | % |
|---|---|---|
| 1h+ | 1.293 | 36.9% |
| 15min | 1.004 | 28.7% |
| 5min | 799 | 22.8% |
| diário+ | 404 | 11.5% |

### 3.4 purple-lamp-tree — rotação e hedge

- 1.063 markets únicos, **3.29 trades/market médio**, máximo **45 trades num único market**
- **280 pares Up+Down em <60s** no mesmo conditionId (hedge/inversão dinâmica sem usar SELL)

### 3.5 purple-lamp-tree — distribuição horária (UTC)

Pico: 03h UTC (219), 17-18h UTC (209-218).
Vale: 06h UTC (65), 10-11h UTC (82-85).

### 3.6 ares_link — distribuição de preço

| Faixa | Trades |
|---|---|
| 0.40-0.60 | 45 (44%) |
| 0.70-0.80 | 14 |
| 0.00-0.10 | 12 |
| 0.20-0.30 | 12 |
| 0.30-0.40 | 10 |
| 0.10-0.20 | 7 |

---

## 4. Padrões transversais entre as 2

### Coincidências
- **Ambas operam binários crypto Up/Down de janela curta.**
- **Ambas fazem entrada em ambos os lados do mesmo market** — purple-lamp-tree 280 pares em <60s (16% dos markets), ares_link 8/35 markets com both sides (23%).
- **Ambas têm tickets calibrados ao book** — pequenos em altcoins/book raso, grandes onde tem profundidade.
- **Ambas evitam SELL explícito** — purple-lamp-tree 0 SELLs, ares_link 0 SELLs (usa trade oposto se precisar flipar).

### Diferenças cruas
| Eixo | purple-lamp-tree | ares_link |
|---|---|---|
| Volume total | $101k em 2d | $228k em 2d |
| Trades | 3.500 | 103 |
| Ticket médio | $29 | $2.215 |
| Ticket máximo | ~$500 | **$36.307** |
| Janela principal | 1h (37%) | 5min (100%) |
| Diversificação ativo | BTC/ETH/SOL/XRP | BTC only |
| Perfil inferido | Bot multi-estratégia | Market-maker profissional |
| Fills de $30k+? | Não | Sim (múltiplos) |

### Anti-padrão observado (o que NENHUMA faz)
- Nenhuma usa stop-loss ativo. Stop é a resolução automática do market.
- Nenhuma opera em mercados de resolução lenta (semanas/meses). O tempo de feedback é curto (minutos a 1 hora).
- Nenhuma faz SELL convencional — usam trade oposto como hedge/unwind.

---

## 5. O que essas observações sugerem (não prescrevem)

Se você (Claude-brain) for operar crypto com essas observações como contexto, há perguntas honestas que mudam drasticamente a aplicabilidade:

1. **Você tem input externo de preço live?** purple-lamp-tree provavelmente lê BTC/ETH/SOL/XRP live (Binance WS ou similar) pra decidir. Sem esse input, operar janela de 15min vira coin-flip.
2. **Qual a sua latência de decisão?** Se seu ciclo é 30-60s, janelas 15min e 1h são viáveis. 5min não. Poll-rate do bot atual precisa ser checado.
3. **Qual o seu capital?** Ticket $29 com $1k de banca = 2.9% por trade (razoável). Com $10k de banca = 0.29% — o edge absoluto pode não valer custo operacional.
4. **Você tolera posições simultâneas em múltiplos markets?** purple-lamp-tree tinha tipicamente 5-10 posições abertas em paralelo (BTC+ETH+SOL+XRP em janelas sobrepostas). Precisa suportar isso no risk model.
5. **Você aceita hedgear via trade oposto em vez de SELL?** Isso é peculiaridade importante dessas wallets — reduz fees mas dobra capital bloqueado até resolver.

Essas perguntas não têm resposta ainda no projeto. Identificá-las é parte do valor desta análise — as wallets mostram um *modo de operar* que exige pré-requisitos técnicos que o bot atual pode ou não ter.

---

## 6. Caveats de método (resumo)

- P&L calculado ignorando fees (Polymarket cobra 0-2%).
- Resolução inferida por `last_price` do CLOB (0.95/0.05). Falha em markets arquivados.
- `purple-lamp-tree` tem offset_cap = só últimos 2 dias. Amostra pode não ser representativa do histórico completo.
- `ares_link_wallet` só 2 dias e zero resolvidos — praticamente sem sinal estatístico, apenas qualitativo.
- Edge estatístico 54.5% em n=145 tem IC amplo (46-62%). Não conclusivo.
- "Zero SELL" pode refletir só o intervalo coletado; wallet pode ter feito SELLs antes do offset_cap.

---

## 7. Perguntas novas levantadas pelos dados

1. **Como a purple-lamp-tree escolhe o ticket ($2 em 0.00-0.10 vs $61 em 0.90-1.00)?** É Kelly? Fixed-fraction? Isso importa — se for Kelly, requer estimativa de probabilidade Bayesiana, não só preço.

2. **A ares_link é market-maker consciente ou alguém testando com capital grande?** 8 fills de $36k em 2 dias = ~$290k gross; se for market-making com PnL positivo, é um dos operadores sérios desses markets. Se foi liquidação, é exatamente o oposto. Sem resolução dos markets, não dá pra saber.

3. **Os 280 pares Up+Down em <60s da purple-lamp-tree são intencionais ou reação?** Se intencionais = estratégia de arb/hedge ativa que vale replicar. Se reação = ela erra e corrige. A diferença muda se isso vira input de decisão ou não.

4. **O preço fixo 0.74 da ares_link é sinal de ordem limit?** Se sim, ela é maker passiva esperando ser takada. Se não, é taker pagando preço de book e a concentração é coincidência. Em book em tempo real dá pra confirmar — em CSV histórico é inferência.

5. **O pico horário 03h UTC da purple-lamp-tree bate com algum fluxo específico?** 03h UTC = 23h ET = fechamento de sessão americana de ações / início de sessão asiática. Pode ser janela de baixa liquidez onde oportunidades aparecem.

---

## 8. Arquivos companheiros nesta pasta

- `purple-lamp-tree.csv` — 3.500 trades raw (offset_cap)
- `ares_link_wallet.csv` — 103 trades raw
- `external_wallets.md` — mini-perfis com números agregados (inclui a wallet weather removida desta análise)
- `external_wallets_metrics.json` — métricas estruturadas JSON
- `external_wallets_deep_stats.json` — estatísticas detalhadas das 2 wallets crypto
