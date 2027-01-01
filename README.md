# Browser Incremental & Ocean-Drain Progression Math (MIT Dataset)

Open MIT reference formulas and JSON curves for modeling multi-order-of-magnitude ($10^0 \to 10^{21}$ liters) idle/clicker economies in vanilla JavaScript and Web Workers, extracted from **[Drink the Ocean](https://drinktheocean.io/)**.

## Dataset & Reference Formulas

- **Structured JSON**: [`data/ocean-progression-curves.json`](data/ocean-progression-curves.json) — real geophysical water-body volume anchors ($2.5 \times 10^6\text{ L}$ Olympic pool up to $1.335 \times 10^{21}\text{ L}$ global ocean volume) paired with 6 exponential generator cost/yield tiers.
- **Live Browser Reference**: Play and inspect live tick pacing at **[drinktheocean.io](https://drinktheocean.io/)**.

### 1. Closed-Form Bulk Purchase Cost ($\times 10 / \times 100 / \text{Max}$)

For a generator with base cost $C_0$, geometric growth factor $r \in [1.15, 1.17]$, and current owned count $n$, buying $k$ units in one frame avoids loop drift via the geometric series sum:

$$C_{\text{bulk}}(n, k) = C_0 \cdot r^n \cdot \frac{r^k - 1}{r - 1}$$

Maximum affordable units $k_{\max}$ for current balance $B$:

$$k_{\max} = \left\lfloor \log_r\left(1 + \frac{B \cdot (r - 1)}{C_0 \cdot r^n}\right) \right\rfloor$$

### 2. Background Tab Drift Prevention

Browsers throttle `requestAnimationFrame` and `setInterval` to $\ge 1000\text{ ms}$ in hidden tabs. Use wall-clock `performance.now()` / `Date.now()` deltas rather than fixed frame counters so liters-per-second throughput in [Drink the Ocean](https://drinktheocean.io/) stays deterministic across active and background tabs.

## License

MIT © 2027
