# Hedged LLM Request Simulator

A single-file demo (`index.html`, inline CSS and JS, no dependencies) showing how hedged requests affect tail latency for LLM calls.

A hedged request sends a second copy of a request if no first token has arrived after a set delay, then uses whichever copy answers first.

## Controls

- **Hedge delay:** 0.5 to 4 s (default 2.0)
- **Stall rate:** 0 to 10% (default 2)
- **Correlated stalls:** the second copy stalls whenever the first one does
- **Run simulation:** reruns with the same seed. Results also update as you change controls.

It reports p50 wait (with hedging), p99 wait without and with hedging, and the percentage of calls that sent an extra copy.

## Run it

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Demo data disclaimer

**All numbers are demo simulation data, not live API measurements.** No API is called. The model assumptions are invented for illustration and do not describe any provider:

- 20,000 seeded pseudo-random calls
- Normal time to first token: lognormal, median 0.8 s
- Stalled calls add a uniform 10 to 30 s
- Hedged wait: `min(first, delay + second)` if `first > delay`, otherwise `first`

The simulation does not model cost beyond counting extra copies, rate limits, or the effect of added load on latency.

## Screenshots

![Hedged request simulator at default settings, demo data only](screenshot-default.png)

*Default settings (2.0 s hedge delay, 2% stall rate): p99 falls from 19.78 s to 2.79 s with 2.4% extra copies. Demo simulation data only.*

![Hedged request simulator with correlated stalls on, demo data only](screenshot-correlated.png)

*Correlated stalls on: p99 only falls to 17.21 s, because the second copy stalls too. Demo simulation data only.*
