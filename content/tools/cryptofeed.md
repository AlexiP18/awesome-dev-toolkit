---
name: cryptofeed
url: 'https://github.com/bmoscon/cryptofeed'
category: Backend & APIs
conjunto: recursos
tags:
  - python
  - websocket
  - crypto
  - market-data
status: to_try
date_added: '2026-12-16'
created_at: '2026-12-16T04:15:10.692Z'
source_tweet: 'https://x.com/EthanLinAI/status/2132692228011413645'
author: Ethan Lin
author_handle: EthanLinAI
entry_type: tool
company: Ethan Lin
classified_by: Importado del vault
---
# cryptofeed

> Framework WebSocket en Python que unifica datos de mercado cripto en tiempo real de varios exchanges con una sola interfaz de callbacks.

**👤 Publicado / Recomendado por:** Ethan Lin ([@EthanLinAI](https://x.com/EthanLinAI))

## 💡 ¿Por qué destaca?
- Order book con precios Decimal, sin errores de coma flotante

- El order book es un dict por precio: usa max(book.bids) y min(book.asks)

- En la prueba del autor Coinbase y Binance fallaron por restricciones regionales

## 📝 Notas Personales (Segundo Cerebro)
- ⚡ One Python library. One callback interface. Live crypto market data from multiple exchanges.
That’s cryptofeed — a unified WebSocket framework that lets you consume real-time market data without writing separate integrations for every exchange.
I put it through a live test.
📊 Live market feeds
Kraken BTC-USD ticker
OKX BTC-USDT trades
47 ticker updates + 221 trades in 60 seconds
First data arrived in just 7.4 seconds.
📈 The order book test was even better.
An order book is the live list of buy and sell orders on an exchange.
My OKX test delivered:
First snapshot in 6.6 seconds.
331 updates in 24 seconds.
400 price levels on each side.
Prices represented as Python Decimal.
That last detail matters: exact decimal arithmetic means no floating-point rounding errors creeping into financial calculations.
⚠️ A couple of things to watch out for:
1️⃣ The order book API uses dictionaries keyed by price, not indexed lists. book.bids[0] throws a KeyError.
Use max(book.bids) for the best bid and min(book.asks) for the best ask.
2️⃣ Coinbase and Binance failed at startup from my test environment — Coinbase returned 401, Binance 451. These appear to be regional access restrictions, not library bugs.
🔥 Why it’s worth trying:
If you’re building crypto trading bots, arbitrage scanners, market monitors, or real-time order-flow analytics across multiple exchanges, cryptofeed can save you a huge amount of WebSocket integration work.
Just make sure you understand its order book API before putting it into production.
🔗 GitHub: https://t.co/ISn0fO4XvC
#Crypto #MarketData #WebSocket #Python #OpenSource

## 🔗 Referencias
- Repositorio de código (GitHub): [https://github.com/bmoscon/cryptofeed](https://github.com/bmoscon/cryptofeed)
- Tweet origen: [Ver en X](https://x.com/EthanLinAI/status/2132692228011413645)
