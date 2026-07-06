# Automação Profit (NTSL) — Trend Pullback Multi-Filtro para WINFUT / WDOFUT

Estratégia de daytrade em NTSL (linguagem do Profit / Nelogica) para mini-índice (WINFUT) e mini-dólar (WDOFUT), desenhada com foco em expectativa positiva no longo prazo: segue tendência, entra em pullback com confluência de filtros, usa **stop técnico curto** e **alvo dinâmico por volatilidade** dentro das faixas:

- **WIN**: alvos entre **100 e 500 pontos**, stop máximo de 150 pontos (parametrizável)
- **WDO**: alvos entre **5 e 10 pontos**, stop máximo de 3 pontos (parametrizável)

Código: [`src/trend_pullback_win_wdo.txt`](src/trend_pullback_win_wdo.txt)

---

## Como funciona a estratégia

### Filtros de regime (o robô só opera quando TODOS estão ok)

| Filtro | Ferramenta | Regra |
|---|---|---|
| Tendência | EMA9 × EMA21 + SMA200 intraday | Compra: EMA9 > EMA21 e preço acima da SMA200 (venda simétrica) |
| Força da tendência | ADX(14) | ADX ≥ 22 — evita mercado lateral, principal destruidor de setups seguidores |
| Volatilidade | ATR(14) de Wilder (calculado manualmente) | ATR dentro de faixa mín/máx — evita mercado morto e dias anormais (notícia/circuit breaker) |
| Fluxo do dia | VWAP intradiária (calculada manualmente, acumulada desde a abertura) | Compra só acima da VWAP; venda só abaixo |
| Momentum | Histograma MACD 12/26/9 (EMAs recursivas manuais) | Histograma virando a favor da entrada |
| Barreiras | Máxima/mínima do dia anterior (`HighD(1)` / `LowD(1)`) | Não compra colado em resistência nem vende colado em suporte |
| Horário | Janela de operação | Entradas só entre 09:30 e 16:00; **zeragem compulsória às 16:45** |

### Gatilho de entrada (compra; venda é simétrica)

1. Tendência de alta confirmada pelos filtros acima;
2. Pullback: o preço tocou a região da EMA21 (com tolerância de 0,25 ATR) nas últimas 5 barras;
3. Candle de retomada: fecha acima da EMA9, candle de alta com fechamento no terço superior da barra;
4. Histograma MACD subindo;
5. Stop técnico calculado ≤ teto de pontos do ativo **e** alvo ≥ 1,5× o risco — senão o trade é descartado (filtro de qualidade).

### Stops (curtos e técnicos)

- **Stop inicial**: fundo/topo dos últimos 8 candles, com folga de 0,1 ATR;
- Se o stop técnico ficar maior que o teto (150 pts WIN / 3 pts WDO), **a entrada não acontece**;
- **Breakeven**: após o trade andar 1R a favor, o stop vai para o preço de entrada;
- **Trailing**: após 1,5R, stop móvel a 2,5 ATRs da máxima/mínima favorável (estilo chandelier) — é o que permite capturar a parte alta da faixa de alvos (400–500 pts no WIN).

### Alvos dinâmicos

`alvo = 2 × ATR`, limitado à faixa do ativo (WIN: 100–500 pts; WDO: 5–10 pts). Em dias de volatilidade alta o alvo estica; em dias comuns fica na parte baixa da faixa.

### Gestão de risco diária (essencial para o longo prazo)

- Limite de perda diária (padrão: 300 pts WIN / 8 pts WDO) → para de operar no dia;
- Meta de ganho diária opcional (padrão: 900 pts WIN / 24 pts WDO) → para de operar no dia;
- Máximo de 4 trades/dia e 2 perdas consecutivas;
- Espera de 2 barras após encerrar um trade (evita re-entrada impulsiva no mesmo movimento);
- Zeragem compulsória às 16:45 — nenhuma posição passa do intraday.

### Detecção automática do ativo

O mesmo código funciona nos dois ativos: se o preço do gráfico for > 50.000, aplica o perfil WIN; senão, o perfil WDO. Todos os valores dos dois perfis são parâmetros (`input`) e podem ser otimizados.

---

## Instalação no Profit

1. No Profit, abra o **Editor de Estratégias** (menu Ferramentas / Automação → Editor de Estratégias — NTSL);
2. Crie uma **nova estratégia de execução**, dê um nome (ex.: `TrendPullback WIN WDO`);
3. Cole todo o conteúdo de `src/trend_pullback_win_wdo.txt` e **compile**;
4. Abra um gráfico de **WINFUT ou WDOFUT no tempo de 5 minutos** (recomendado);
5. Aplique a estratégia pelo módulo de **Execução de Estratégias**:
   - **Quantidade de contratos**: definida na janela de execução (comece com 1);
   - **Modo de execução**: recomendo **"a cada alteração de preço" (tick a tick)** — é o que faz stop, breakeven e trailing funcionarem dentro do candle. Em execução "no fechamento do candle" a estratégia também funciona, mas os stops só são avaliados no fechamento (escorregam mais);
   - Comece **sempre em conta simulador**.

## Backtest e validação (obrigatório antes de conta real)

1. Rode o **backtest/replay** do próprio Profit no WINFUT e no WDOFUT em 5 minutos, com pelo menos 3–6 meses de dados;
2. Confira: fator de lucro > 1,3, drawdown máximo tolerável, nº de trades suficiente (> 100) para significância;
3. Use a **otimização de parâmetros** do Profit com parcimônia — otimize poucos parâmetros por vez (ex.: `AdxMinimo`, `FatorAlvoATR`, `BarrasSwing`) e valide em período fora da amostra (walk-forward). Otimizar tudo de uma vez gera curva ajustada ao passado que não se sustenta;
4. Rode **30+ dias em simulador em tempo real** antes de qualquer contrato real;
5. Em conta real, comece com 1 contrato e só aumente após 1–2 meses consistentes.

## Parâmetros principais

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `HoraInicio` / `HoraFimEntradas` / `HoraZeragem` | 930 / 1600 / 1645 | Janela de operação (HHMM) |
| `PeriodoEmaCurta` / `PeriodoEmaLonga` / `PeriodoTendencia` | 9 / 21 / 200 | Médias de tendência |
| `SuavizacaoADX` / `PeriodoADX` / `AdxMinimo` | 9 / 14 / 22 | Filtro de força da tendência |
| `PeriodoATR` / `FatorAlvoATR` | 14 / 2.0 | Volatilidade e tamanho do alvo |
| `FatorTrailingATR` / `GatilhoTrailing` / `GatilhoBreakeven` | 2.5 / 1.5 / 1.0 | Trailing e breakeven (em R) |
| `RRMinimo` | 1.5 | Relação alvo/risco mínima para aceitar o trade |
| `BarrasPullback` / `BarrasSwing` / `EsperaAposSaida` | 5 / 8 / 2 | Estrutura do pullback e do stop técnico |
| `AlvoMinWin` / `AlvoMaxWin` / `StopMaxWin` | 100 / 500 / 150 | Faixa de alvo e teto de stop do WIN (pontos) |
| `AlvoMinDol` / `AlvoMaxDol` / `StopMaxDol` | 5 / 10 / 3 | Faixa de alvo e teto de stop do WDO (pontos) |
| `LimitePerdaDiaWin` / `MetaGanhoDiaWin` | 300 / 900 | Circuit breaker diário do WIN (pontos) |
| `LimitePerdaDiaDol` / `MetaGanhoDiaDol` | 8 / 24 | Circuit breaker diário do WDO (pontos) |
| `MaxTradesDia` / `MaxPerdasSeguidas` | 4 / 2 | Limites de atividade diária |
| `UsarMetaDiaria` | 1 | 1 = para ao bater a meta; 0 = ignora a meta |

## Solução de problemas de compilação

O NTSL varia um pouco entre versões do Profit. Se a compilação apontar erro:

- **`ADX`**: o código usa `ADX(SuavizacaoADX, PeriodoADX)` (média, período). Se sua versão aceitar apenas um argumento, troque por `ADX(PeriodoADX)`; se a ordem for outra, inverta os argumentos;
- **`Volume`**: se não existir, troque por `Quantity` (volume em quantidade) — para a VWAP qualquer um dos dois funciona como peso;
- **`HighD/LowD`**: exigem que o gráfico tenha histórico diário carregado; se retornarem 0, o filtro de barreira fica inativo nos primeiros dias de dados (sem erro).

Os demais cálculos sensíveis (ATR, MACD, VWAP) são feitos manualmente no código justamente para não depender de assinaturas de funções nativas.

## Limitações e avisos importantes

- **Correlação WIN×WDO**: o NTSL executa sobre o gráfico de **um único ativo** — a linguagem não permite ler cotações de outro símbolo dentro de uma estratégia de execução. Por isso a correlação entre dólar e índice não pode ser codificada diretamente; a estratégia usa correlações internas do próprio ativo (preço × VWAP, momentum × tendência, volatilidade). Se quiser o efeito de diversificação, rode a estratégia simultaneamente nos dois ativos, cada uma em seu gráfico;
- O resultado diário usado nos bloqueios é calculado em **pontos por contrato** e é uma aproximação (usa o preço no momento do envio da ordem de saída);
- **Nenhuma estratégia garante lucro.** Backtest positivo não garante resultado futuro. Futuros alavancados podem gerar perdas superiores ao capital investido. Use limites de risco, comece no simulador e opere com capital que pode perder.
