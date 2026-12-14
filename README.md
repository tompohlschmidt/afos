# afos

arbitrage free option surfaces - from andreasen & huge over buehler & ryskin to sanos

I implement different methods for arbitrage free option price surfaces on S&P 500 options. Everything is in one notebook and uses the same data snapshot (yfinance, 14 December 2026).

So far I have done Andreasen & Huge. Next are Buehler & Ryskin and then SANOS.

What is in the Andreasen & Huge part:
- mid prices of SPX options
- forwards from put-call parity
- removing butterfly and calendar arbitrage
- calibrating the local volatility with one implicit finite difference step per maturity
- implied volatilities and risk-neutral densities from the calibrated model

![Smiles](figures/smiles.png)

![Calibrated implied volatilities](figures/model_iv.png)

![Densities](figures/densities.png)

Papers:
- Andreasen & Huge (2011), Volatility Interpolation
- Buehler & Ryskin (2015), Discrete Local Volatility for Large Time Steps
- Buehler et al. (2026), SANOS
