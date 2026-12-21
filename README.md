<div align="center">

# 📈 Expert Advisor — Motor Algorítmico Quantitativo (XAUUSD · MT5)

**Robô algorítmico proprietário desenvolvido em MQL5 para execução automatizada no par XAUUSD (Ouro) via MetaTrader 5, combinando detecção de canais de rompimento, filtros estatísticos de regime (ADX & CHOP Index) e gestão quantitativa de risco.**

[![MQL5](https://img.shields.io/badge/MQL5-MetaTrader%205-0E7490?style=for-the-badge)](docs/risk-engine.md)
[![Asset](https://img.shields.io/badge/Ativo-XAUUSD%20(Ouro)-D4AF37?style=for-the-badge)](docs/risk-engine.md)
[![Backtest Quality](https://img.shields.io/badge/Backtest-100%25%20Ticks%20Reais-16A34A?style=for-the-badge)](reports/backtest_xauusd_m5_2026.xlsx)
[![Profit Factor](https://img.shields.io/badge/Profit%20Factor-2.42-2563EB?style=for-the-badge)](reports/backtest_xauusd_m5_2026.xlsx)
[![Proprietary](https://img.shields.io/badge/License-All%20Rights%20Reserved-b38e44?style=for-the-badge)](LICENSE)

> **Nota sobre Propriedade Intelectual:** Este repositório é uma **vitrine pública de arquitetura, gestão de risco e resultados de simulação histórica**. O código-fonte MQL5 proprietário e os binários `.ex5` são mantidos em ambiente privado fechado.

</div>

---

## 🎯 Visão Geral

O **Expert Advisor — Funcionário Automatizado** é um sistema de execução algorítmica desenvolvido integralmente em **MQL5** para operação sistemática no par **XAUUSD (M5)**.

Projetado com foco em **disciplina estatística, controle rígido de drawdown e baixa intervenção manual**, o motor suporta tanto detecção automática de canais de preço quanto operação semi-automática sobre zonas definidas pelo operador, aplicando filtros de tendência, proteção automática de capital (*break-even*) e controle de exposição por janela horária e calendário.

---

## 📊 Resultados Verificados de Backtest (100% Ticks Reais)

Métricas consolidadas diretamente do relatório oficial do **MetaTrader 5 Strategy Tester** ([`reports/backtest_xauusd_m5_2026.xlsx`](reports/backtest_xauusd_m5_2026.xlsx)):

![Curva de Capital e Drawdown Histórico XAUUSD](assets/03-curva-capital-backtest.png)

| Métrica | Resultado Verificado | Contexto / Metodologia |
|---|---|---|
| **Ativo & Timeframe** | `XAUUSD` · `M5` | Jan/2026 – Jul/2026 (`40.653` barras) |
| **Qualidade da Simulação** | **100% Ticks Reais** | **`32.537.074` ticks** processados |
| **Capital Inicial / Alavancagem** | `USD 100.000,00` · `1:50` | Gestão de risco configurada em `1%` por operação |
| **Lucro Líquido Total** | **+USD 45.969,35 (+45,97%)** | Lucro bruto `+$78.273,60` / Perda bruta `-$32.304,25` |
| **Fator de Lucro (Profit Factor)** | **2,42** | Retorno esperado (Payoff): **USD 383,08 / trade** |
| **Taxa de Acerto (Win Rate)** | **75,00% (`90 / 120`)** | Vendidas: `77,97%` (`59`) · Compradas: `72,13%` (`61`) |
| **Drawdown Máximo (Saldo / Equity)** | **2,23% / 2,75%** | Máximo de **3 perdas consecutivas** (vs. **21 ganhos**) |
| **Fator de Recuperação / Corr. LR** | **11,44 / 0,99** | Alta consistência linear na curva de capital |

> **Aviso Legal:** *Os números acima referem-se exclusivamente a simulação histórica em dados reais de ticks no Strategy Tester do MetaTrader 5. Resultados passados não constituem promessa ou garantia de rentabilidade futura.*

---

## 🖼️ Execução em Gráfico & Painel HUD no MetaTrader 5

| Execução de Rompimento com Take Profit & Painel HUD | Detecção de Canal C1 & Filtros de Regime (CHOP / Tendência) |
|---|---|
| ![Operação Real XAUUSD com Take Profit](assets/01-execucao-xauusd-tp.png) | ![Detecção de Canal C1 no MetaTrader 5](assets/02-deteccao-canal-c1.png) |

---

## 🏗️ Arquitetura do Motor de Decisão

```mermaid
flowchart LR
    subgraph Feed["📡 Ingestão de Mercado (MT5)"]
        TICKS["Stream de Ticks & Velas<br/>(XAUUSD · M5)"]
        CAL["Guardas de Sessão & Calendário<br/>(Horário Limite · Bloqueio · Dia)"]
    end

    subgraph Signal["📐 Detecção & Filtragem de Regime"]
        CR["Detector de Canal (CR)<br/>Automático ou Semi-Manual"]
        FLT["Filtros Estatísticos<br/>ADX (14) + CHOP Index (14)<br/>+ Pullback & CHOP Pending"]
    end

    subgraph Risk["🛡️ Motor Quantitativo de Risco"]
        LOT["Dimensionamento Dinâmico de Lote<br/>(% do Saldo ou USD Fixo)"]
        EXEC["Execução & Gestão de Trade<br/>(Stop Loss · Take Profit · Break-Even)"]
        BST["Modo Booster Multi-Ciclo<br/>(Limites de Take/Stop · Proteção Diária)"]
    end

    subgraph HUD["🖥️ Observabilidade em Gráfico"]
        PNL["Painel HUD ao Vivo<br/>(Risco · Ciclo · Spread · Histórico)"]
    end

    TICKS --> CAL --> CR --> FLT
    FLT -->|Sinal Validado| LOT --> EXEC --> BST
    EXEC --> PNL
    BST --> PNL
```

---

## 🧠 Pilares de Engenharia Quantitativa

| Pilar | Comportamento do Sistema |
|---|---|
| **Detecção de Canal (CR)** | Opera em modo totalmente automático (projeção dinâmica baseada em velas de abertura da janela definida) ou semi-manual sobre níveis traçados no gráfico. |
| **Filtros de Regime (ADX + CHOP)** | Bloqueia entradas em mercados lateralizados (*choppy*) exigindo tendência mínima no **ADX** e limite superior de lateralidade no **CHOP Index**, com memória de rompimento pendente (*CHOP Pending*). |
| **Dimensionamento Dinâmico de Lote** | Calcula automaticamente o volume exato da ordem com base na distância do stop e no risco máximo permitido (`%` do capital líquido ou valor fixo em USD). |
| **Proteção de Posição & Horário** | Aciona *Break-Even* automático por multiplicador, limita ordens diárias, bloqueia horários de baixa liquidez e encerra exposição no horário limite configurado. |
| **Modo Booster Multi-Ciclo** | Controla ciclos consecutivos sob travas rígidas de ganhos/perdas máximos e limites de amplitude de canal (pontos mínimos/máximos). |
| **HUD Operacional Integrado** | Exibe em tempo real diretamente no gráfico o risco ativo, estado do ciclo, leitura de `CHOP`/`ADX`, spread instantâneo e histórico resumido do dia. |

---

## 📚 Documentação & Evidências

- 🛡️ [**Especificação do Motor de Risco & Metodologia de Backtest**](docs/risk-engine.md) — detalhamento dos filtros estatísticos, máquina de estados do Modo Booster e critérios de validação em ticks reais.
- 📑 [**Relatório Completo do Strategy Tester (Excel)**](reports/backtest_xauusd_m5_2026.xlsx) — exportação oficial do MetaTrader 5 com todas as 120 operações simuladas.

---

<div align="center">

**Desenvolvido por [Paulo Henrique Matos de Souza](https://github.com/paulobankai)** · Engenharia de Dados, Automação Algorítmica & Python

</div>
