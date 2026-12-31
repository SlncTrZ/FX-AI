# FX-AI

**Quantitative market observation and guarded trading infrastructure.**

FX-AI separates strategy logic from financial risk controls and broker execution reconciliation. Its production architecture supports portfolio monitoring, advisory analysis, shadow evaluation, and configurable risk management.

## Explore the showcase

- [Interactive indicator demo](demo.html) — download and open locally in a browser. All chart data is synthetic.
- [Indicator library](src/forex_ai/market/indicators.py) — broker-independent mathematical tools including moving averages, RSI, ATR, Bollinger Bands, DMI/ADX and MACD.
- [Numerical regression tests](tests/) — offline checks using synthetic inputs.

```text
Market data → Quantitative indicators → Strategy evaluation
                                  → Risk controls → Execution reconciliation
```

The diagram describes the production platform. This repository contains only the selected generic indicator module, synthetic tests, and an offline visual demonstration. It is **not** an installable trading platform and has no broker connection.

## Run locally

Python 3.12+ (use an activated virtual environment). From the repository root, run the same commands in PowerShell or Bash:

```sh
python -m pip install pytest tzdata
python -m pytest -o pythonpath=src tests
```

The `tzdata` package supplies IANA time zones on systems such as Windows that do not ship the database.

## Scope and license

The files in this public repository are licensed under [MIT](LICENSE). The complete operational implementation, proprietary strategies, private documentation, deployment configuration, credentials, historical data and live trading records are excluded.

No trading performance or suitability is represented. This showcase is part of the FX-Suite project.

## Related projects

- [FX-News](https://github.com/SlncTrZ/FX-News) — financial-news processing showcase.
- [Mei-Quant-LAB](https://github.com/SlncTrZ/Mei-Quant-LAB) — quantitative research showcase.
