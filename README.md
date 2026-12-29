# QMon Monitor

**Android companion for a rule-based daily crypto strategy — with gyroscope-driven naked-eye 3D interaction.**

QMon Monitor v2.6.0 monitors a daily-timeframe quantitative strategy covering BTC, ETH, SOL and DOGE via Binance public REST/WebSocket APIs. It applies a strict written rulebook, delivers risk alerts, and **never places orders**. The public build contains no private API keys; users may enter their own.

> 中文简介：QMon Monitor 是日线级四币（BTC/ETH/SOL/DOGE）量化策略的 Android 监控端，接入币安公开行情，规则手册驱动、只提醒不下单。最大卖点是陀螺仪裸眼 3D 交互——倾斜手机，深色钢琴烤漆拟物界面随之产生真实视差与反光，像手里握着一块玻璃仪表。

## 📱 Gyroscope naked-eye 3D

Tilt the phone and the interface responds like a physical object: layered panels shift with real parallax, highlights sweep across the piano-lacquer surfaces, and depth separates foreground from background — no glasses, no gimmick toggle. The app declares accelerometer + gyroscope hardware features and listens to `deviceorientation` to drive the effect, tuned and debugged on a real REDMI K90 Max / HyperOS device.

## Screenshots

| Risk radar | Alerts (alerts only, no orders) | Signal chart |
|---|---|---|
| ![Risk radar](screenshots/quant-1.jpg) | ![Alerts](screenshots/quant-2.jpg) | ![Chart](screenshots/quant-3.jpg) |

## Highlights

- **Rulebook-driven strategy** — three SMA-pair voting (10/50, 10/30, 5/20) for trend detection; no discretionary trading.
- **ATR14 risk engine** — dynamic position sizing and trailing stops based on volatility.
- **60/40 hedge structure** — 60% spot-long + 40% 3x isolated-margin short.
- **X10 circuit breaker** — forced exit signal on a 10% single-day drop.
- **Alerts only** — sound/vibration risk alerts; the app never submits orders. No private API keys in the public build.
- **Always-on monitoring** — foreground service, boot receiver, battery-optimization exemption handling.
- **Adaptive reconnection** — state recovery across mobile-network changes and Clash proxy IP switching.
- **Built with multi-model AI collaboration**, debugged on real hardware (REDMI K90 Max / HyperOS).

## Strategy summary

| Component | Rule |
|---|---|
| Universe | BTC, ETH, SOL, DOGE (daily timeframe) |
| Trend | SMA voting: 10/50, 10/30, 5/20 |
| Sizing / stops | ATR14 dynamic sizing, trailing stops |
| Structure | 60% spot long + 40% 3x isolated short hedge |
| Circuit breaker | X10: exit on −10% single-day move |

## Permissions

Internet and network state (market data), foreground service + wake lock (background monitoring), notifications and vibration (risk alerts), boot completed (restart monitoring), battery-optimization exemption request. No contacts, location, camera or storage access.

## Disclaimer

This is a personal monitoring tool shared for educational purposes. It is **not investment advice**, does not place orders, and makes no return claims. Cryptocurrency trading carries substantial risk; do your own research.
