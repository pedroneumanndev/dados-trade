# Identificação de Padrões e Explicações — mercados de geopolítica (Iran/Israel)

> **Leitor pretendido:** outro Claude que vai operar o loop de trading real (Claude-brain).
> **Intenção:** descrever o que foi observado nos 199 mercados Iran/Israel resolvidos nos 194 dias,
> explicar a lógica inferida, mostrar o que deu certo **e** o que deu errado / ficou ambíguo.
> **NÃO é prescrição.** Nenhuma linha aqui diz "faça X". São observações + hipóteses.
> Cabe a você decidir o que vira input de decisão e o que fica só como contexto.

---

## 0. Contexto de coleta

- **Período:** 2025-10-07 a 2026-04-19 (194 dias)
- **Fonte:** `data-api.polymarket.com/trades?market=<cid>` agregado sobre 300 markets do slice Iran/Israel
- **Tamanho raw:** 760.213 fills de 142.564 wallets únicas em 233 markets únicos (207 contando resolvidos conforme heurística)
- **Temas cobertos:** `doom` (strikes, regime fall, attacks) — maioria; `peace` (ceasefire, deal); `leader` (Khamenei/Netanyahu out); `outro` (nuclear, economic)
- **Diferença crítica vs crypto:** aqui os mercados resolvem em **semanas a meses**, não minutos. O mercado é dominado por macro-narrativa, não micro-pricing.

---

## 1. Padrão observado 1A — extrema concentração de trades em preços "quase certos"

Dos **483.891 fills BUY** coletados, a distribuição de preço de entrada:

| Faixa de preço | Trades | % | Volume USD | % vol |
|---|---|---|---|---|
| 0.00-0.10 | 121.796 | 25.2% | $2.9M | 1.6% |
| 0.10-0.20 | 22.437 | 4.6% | $1.3M | 0.7% |
| 0.20-0.30 | 16.569 | 3.4% | $1.3M | 0.7% |
| 0.30-0.40 | 12.973 | 2.7% | $1.5M | 0.8% |
| 0.40-0.60 | 19.624 | 4.1% | $2.4M | 1.4% |
| 0.60-0.70 | 15.466 | 3.2% | $2.7M | 1.5% |
| 0.70-0.80 | 18.754 | 3.9% | $3.6M | 2.0% |
| 0.80-0.90 | 25.993 | 5.4% | $6.0M | 3.4% |
| **0.90-1.00** | **230.279** | **47.6%** | **$156.8M** | **87.8%** |

- **88% do volume está em preço ≥0.90.** Quase todo o dinheiro sério compra "quase certo" (tipicamente NO em "vai acontecer" doom).
- **73% dos trades BUY estão em extremos (<0.10 ou >0.90).** O meio (0.40-0.60) é quase vazio em volume (1.4%).
- **Lógica inferida:** em geopolítica os compradores grandes não estão "apostando direção" — eles estão **vendendo probabilidade residual**. Quem tem $1M quer comprar NO a 0.95 num market sobre "Iran vai cair esta semana?" porque matematicamente é retorno de +5% quase garantido. A massa de volume vai pra esses trades.
- **Implicação:** o mercado funciona como *insurance* — quem tem tese forte sobre "NÃO vai acontecer" vende seguro (comprando NO a preço alto) pra quem quer tail-hedge (comprando YES a preço baixo).

---

## 2. Padrão observado 1B — edge estrutural em YES apesar de hit rate baixo

De 199 mercados resolvidos:
- **YES won: 53** (26.6%)
- **NO won: 146** (73.4%)

Mas o P&L agregado conta uma história diferente:

| Lado | Volume BUY | P&L USD | P&L % |
|---|---|---|---|
| YES buyers | $52.2M | **+$2.743.281** | **+5.26%** |
| NO buyers | $126.4M | **-$1.793.587** | **-1.42%** |
| **Total market** | **$178.6M** | **+$949.694** | **+0.53%** |

- **YES ganha menos markets (27%) mas ganha MAIS em média (+5.26%)**, porque quando ganha, paga múltiplos (compra a 0.10 → paga 10×).
- **NO ganha quase todos os markets (73%) mas perde em média (-1.42%)**, porque quando perde, perde tudo (paga $0.95 por algo que vale $0), e o ganho médio quando ganha é pequeno (~5 centavos).
- **Lógica inferida:** o mercado **sobreprecifica eventos doom sistematicamente**. Traders emocionais pagam prêmio pra comprar "vai acontecer" e cortam o preço de YES acima da probabilidade real. Quem compra YES barato captura esse prêmio ao longo do tempo.
- **Cuidado com a leitura:** não é "compre YES em tudo". É "em markets doom, YES está estruturalmente mal-preçado PRA BAIXO". Em markets "outro" (não-doom), o padrão some ou inverte.

---

## 3. Padrão observado 1C — decomposição por tema

| Tema | Markets | Resolvidos | YES won | NO won | Vol YES | P&L YES% | Vol NO | P&L NO% |
|---|---|---|---|---|---|---|---|---|
| **doom** | 168 | 154 | — | — | $25.1M | **+7.55%** | $101.5M | -1.15% |
| **peace** | 36 | 22 | — | — | $17.0M | +4.13% | $6.7M | **-8.45%** |
| **leader** | 11 | 9 | — | — | $6.8M | +2.76% | $15.0M | -0.02% |
| **outro** | 17 | 14 | — | — | $3.4M | -1.06% | $3.3M | -1.77% |

Hipóteses por tema:
- **doom (+7.55% YES):** maior edge. Mercados tipo "US strikes Iran by <data>", "Will regime fall", "Will nuke be used" são pricing-out eventos raros demais. Quem compra YES a 0.05-0.15 e está paciente captura edge.
- **peace (+4.13% YES em vol pequeno; NO -8.45% em vol menor):** peace é contra-narrativa (ceasefires acontecem mais do que o mercado espera). NO buyers (apostando que NÃO haverá paz) perdem quase 10% em média.
- **leader (neutro):** não tem edge claro. Khamenei/Netanyahu raramente saem por deadline, mas o pricing é mais realista.
- **outro (negativo dos 2 lados):** markets residuais — estatística ruim; possivelmente markets de nicho onde há informação privada dominante.

---

## 4. Padrão observado 1D — cauda-pesada de volume por market

Total de 760k fills espalhados em 233 markets → média ~3.262 trades/market, mediana 3.500 (= offset_cap da API).

- **Máximo de 2.318 wallets únicas em um único market** (markets de alta atenção como "Iran regime fall" atraem participação massiva).
- **Mean wallets/market: 1.064**. Geopolítica é mercado de massa, não de nicho.
- Contraste com crypto purple-lamp-tree: 3.3 trades/market, ~1 wallet/market (cada market é quase exclusivo do bot).
- **Lógica inferida:** geopolítica atrai traders retail que leem notícias. Cada market é arena de narrativa pública. Crypto 15min é arena de bots. São ecossistemas completamente diferentes.

---

## 5. Padrão observado 1E — concentração do topo

142.564 wallets únicas participaram, mas o top 10 fez $33.5M em volume (~19% do total).

**Top 10 wallets por volume no slice Iran/Israel:**

| Rank | Wallet | Volume USD |
|---|---|---|
| 1 | `0xd99f3bec8e060ada0aef0c4057695dd5bc22fcdc` | $6.611.324 |
| 2 | `0xadc2efbf97ce7b25f7a638aabdba196c657cd1c9` | $4.389.707 |
| 3 | `0x89e75fd541c6cb6549f13e98c78b971c8f3e50e9` | $4.086.593 |
| 4 | `0x511653479dbf3a4557d8a2359595d429b90dc5b8` | $3.946.532 |
| 5 | `0x45b39e1f71e47fd4afe4b988ffad690b644735bc` | $3.649.053 |
| 6 | `0xa9e8faf20424f3efbf12abaea0e7069d7546c443` | $3.002.195 |
| 7 | `0xa67197f4bc73c3a9e5b0f3cc08ca3779d5a17716` | $3.000.777 |
| 8 | `0x0f66c5891da180d4620a1838d408e9774b16a9d0` | $2.670.232 |
| 9 | `0x2785e7022dc20757108204b13c08cea8613b70ae` | $2.669.315 |
| 10 | `0xf1229f95edb566fa771f442469d18178106f6ea7` | $2.458.027 |

Essas wallets merecem análise individual (rodar `bot/fetch_external_wallet.py <wallet>` pra cada uma e comparar P&L, hit rate, categoria).

---

## 6. Padrão observado 1F — markets específicos com volume extremamente assimétrico

Markets onde uma das pontas virtualmente dominou o volume de BUY (indicador de forte consenso de mercado, que às vezes é brutalmente errado):

| Questão | Resultado | Vol YES | Vol NO | Quem foi pro matadouro |
|---|---|---|---|---|
| Netanyahu out by March 31? | NO (não saiu) | $7k | $12.5M | Compradores NO ganharam pouco ($16k sobre $12.5M) |
| US strikes Iran by Feb 23, 2026? | NO (não atacou) | $39k | $4.27M | Compradores NO ganharam pouco |
| US strikes Iran by Feb 21/22/20/26 (série) | NO (não atacou) | $15-45k cada | $1.8-2.1M cada | Mesmo padrão — volume massivo em NO, retorno raso |
| US x Iran ceasefire by April 7? | YES (houve) | $7.8M | $62k | Compradores NO foram aniquilados |
| US forces enter Iran by April 30? | YES | $4.6M | $95k | Compradores NO aniquilados |
| Khamenei out by Feb 28? | NO | $3.6M | $31k | Compradores YES aniquilados |
| Iranian regime fall by March 31? | NO | $6k | $3.47M | Compradores NO ganharam pouco |

**Padrão que emerge:**
- Quando o mercado concentra volume MASSIVO em um lado (20×+ desproporção), ele geralmente **acerta** a direção (evento NÃO acontece quando todos acham que não vai acontecer).
- MAS o retorno de acertar é muito pequeno (+1-3% sobre volume, porque entrou a 0.95+).
- Os RAROS markets onde o consenso de volume está errado pagam jackpot pro lado minoritário (compradores YES a 0.01-0.05 recebem 20-100×).
- **Lógica inferida:** a distribuição de P&L é extremamente cauda-pesada. Perder pouco em 90% dos markets + ganhar muito em 10% = edge positivo pra quem tem estômago pra aguentar a sequência de "pequenas perdas".

---

## 7. Perguntas levantadas pelos dados

1. **O edge +5.26% em YES é replicável indo pra frente ou é artefato do período específico?** 194 dias cobrem um período com escalada Iran/Israel atípica. Pode ser que o edge seja contingente ao regime macro atual e suma em momentos de tensão menor.

2. **Por que NO buyers em tema `peace` perdem 8.45%?** Hipótese: quem compra NO em ceasefire markets é ideologicamente comprometido ("não vai dar certo") e paga prêmio pra manter posição mesmo quando odds desfavorecem. Mas é hipótese — precisa ver por wallet se há padrão.

3. **O top-10 de wallets ganha ou perde agregado?** São os que movem $2.5-6.6M cada. Se ganham, replicam a tese de edge; se perdem, o edge está na cauda das wallets pequenas. Análise wallet-por-wallet precisa ser feita.

4. **Existe tempo médio de hold pra YES vencedores?** Se comprador entrou em "Iran regime fall" em novembro e o market só resolve em março, capital ficou 5 meses locked. Isso é aceitável pro teu modelo de capital?

5. **Como os 142.564 wallets se distribuem em categorias?** Quantas são whales ($100k+)? Quantas retail ($100-1k)? Quantas bots sistemáticos? Afeta interpretação de sinais.

---

## 8. Caveats de método

- Resolução usa `last_price` do último trade de cada market no slice — pode confundir em markets multi-outcome ou ambíguos. Números aqui usam a lógica curada em `fresh_iran_israel_pnl.md` quando disponíveis.
- P&L calculado só em BUYs (SELLs são unwinds, não nova exposição). Mesma gotcha descoberta em análise de top 50 political whales.
- Volume por market é cappado por API em 3.500 trades/market → markets de alta atividade (>3500 trades) podem ter sub-representação de fills early.
- 76.8% dos trades estão em preços extremos (<0.10 ou >0.90) → análise de "faixa do meio" tem amostra pequena.
- Nem todos os 233 markets estão resolvidos; 26 abertos ainda podem mudar totais se resolverem.
- Tema classificado via regex nos títulos — pode classificar errado casos borderline (ex: "US-Iran nuclear deal" pode ser peace OU outro).

---

## 9. O que essas observações sugerem (não prescrevem)

Se você (Claude-brain) for operar geopolítica com essas observações como contexto, pré-requisitos importantes:

1. **Horizonte de capital:** markets resolvem em semanas/meses. Seu modelo de capital aceita hold de 60-180 dias por trade?
2. **Risco de concentração:** +7.55% em doom é agregado. Market-a-market, YES pode perder 90% dos casos; edge vem dos raros ganhos 10×. Você tolera drawdown sequencial?
3. **Input de notícias:** geopolítica move com eventos real-world (Trump tweet, strike real, diplomacia). Sem input de news, você opera no escuro.
4. **Tamanho do trade:** ticket médio no slice é ~$350 (760k fills / $178M). Entrar com fills de $10 é coin-flip; entrar com $10k move o book. Calibrar ao book de cada market.
5. **Correlação entre markets:** muitos markets cobrem o mesmo evento com datas diferentes ("US strikes Iran by Feb 15", "Feb 20", "Feb 23"...). Abrir YES em todos = uma única aposta amplificada, não 8 apostas independentes. Risk model precisa desagregar.

---

## 10. Arquivos companheiros nesta pasta

- `geopolitica_iran_israel_trades.csv` — 760.213 fills raw (321MB, não abre no Excel)
- `geopolitica_iran_israel_pnl.md` — resumo destilado original do pipeline (fonte primária dos números de resolução)
- `geopolitica_deep_stats.json` — estatísticas agregadas brutas do analyzer (a ser copiado pra cá)
