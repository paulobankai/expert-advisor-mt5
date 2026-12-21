# 🛡️ Especificação do Motor de Risco & Validação — Expert Advisor (MT5)

Este documento detalha os mecanismos de controle de risco, filtros de regime de mercado e a metodologia de backtesting utilizada na validação do **Expert Advisor (XAUUSD · M5)**.

---

## 1. Camadas de Proteção de Capital

O sistema aplica múltiplas travas independentes antes e durante a execução de qualquer ordem:

1. **Limite de Exposição por Operação:** o tamanho do lote não é fixo; ele é calculado dinamicamente em função da amplitude do canal (`Stop Loss` em pontos) e do risco financeiro parametrizado (`1%` do saldo ou valor fixo em USD), garantindo perda controlada mesmo quando a volatilidade do ouro expande.
2. **Filtros de Sessão e Calendário:** bloqueia aberturas em janelas de spread elevado (virada de dia/baixa liquidez), permite desabilitar dias específicos (ex.: sextas-feiras) e impõe encerramento automático no horário limite da sessão.
3. **Filtro de Amplitude de Canal:** descarta automaticamente canais excessivamente estreitos (ruído) ou excessivamente largos (choques de notícia), operando apenas dentro de uma faixa estatística válida de pontos.
4. **Trava Diária de Frequência e Limite de Ciclo:** controla o número máximo de ordens por dia e encerra o ciclo *Booster* imediatamente ao atingir o teto de takes ou stops configurado.

---

## 2. Filtragem Estatística de Regime de Mercado

Estratégias de rompimento (*breakout*) sofrem principalmente em períodos laterais. Para mitigar falsos rompimentos, o motor combina:

- **ADX (Average Directional Index · período 14):** valida a presença de força direcional mínima antes de autorizar entradas em continuação.
- **CHOP Index (Choppiness Index · período 14):** quantifica o grau de congestão do ativo; acima do limiar configurado, novas entradas são retidas.
- **Memória de Rompimento (`CHOP Pending`) e Filtro de Pullback:** preserva o contexto do rompimento bloqueado sem disparar ordens tardias fora da zona estatística de entrada.

---

## 3. Metodologia de Validação Histórica

Para evitar distorções comuns em simulações baseadas apenas em preços de abertura de barra (*OHLC*):

| Critério | Configuração Adotada no Backtest |
|---|---|
| **Modelagem de Preço** | **100% Ticks Reais** (`32.537.074` ticks históricos reais da corretora) |
| **Janela Avaliada** | `04/01/2026` a `31/07/2026` (`40.653` barras em `M5`) |
| **Custos Operacionais** | Spread real variável por tick + comissões e swaps contabilizados por ordem |
| **Total de Operações** | `120` trades encerrados (`59` vendidos / `61` comprados — equilíbrio direcional) |
| **Estabilidade Estatística** | Fator de Lucro `2,42`, Fator de Recuperação `11,44`, Correlação Linear `0,99` e Drawdown Máximo de Equity de `2,75%` |

---

<div align="center">

*Documentação técnica de referência — código-fonte MQL5 proprietário mantido em ambiente privado.*

</div>
