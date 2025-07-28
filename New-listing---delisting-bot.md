# Bot
* MVP produkční k prodeji
  * Licenční klíče JWT
    * Omezení $ podle zakoupené licence
    * Trademark + licenční klíč v clientOrderId hash (?)
  * Docker image
  * Quarkus native image (nelze dekompilovat)
  * Upravit UI jen pro listing
  * Exchange access key
* Různé TP strategie
  * Část prodat, část držet a trailing stop
  * Manual sell
* Detail daného tokenu
  * Sell tlačítko
  * Graf v s intervalech s tech indikátory
  * Gauge rychlost a její změna počet trades a order book updates
  * Gauge rychlost a její změna objem trades a order book updates
  * Gauge rychlost a její změna ceny trades a order book updates
  * Gauges
    * Průměrný objem trades a order book updates
  * L2 data
    * Sell / buy pressure
  * AI analýzou a asistentem
    * Předlistovací analýza tokenu
    * Polistovačí analýza tokenu a trading
      * Candlestick a chart patterns
      * Volume
      * Gauges
      * Fundamental
      * Prakticky vše zde uvedené
  * Jaký blockchain, kategorie
  * Trading jinde (DEX + CEX)
    * Neudělá žádný velký runup? (arbitrážisti rychle srovnají)
  * On-chain pohyby na blockchainu (na burzu, objem, rychlost, změna, poměr)
  * Fundamental (social, zprávy, komunita, aktivita, repository, analýza kódu)
* Současně více tokenů
* Logging, informace do webu
* Listing scanner (spot + futures)
  * V UI nabídka naskenovaných listingů -> subscribe
  * Listing signály v Telegram group
* Další burzy
* Telegram integrace - aplikace?
* Analýza tokenů do Telegram kanálu, ale i UI
  * Nejdřív ručně, potom s pomocí AI
* SaaS
* Guardrails - max daily spend, per trade cap, circuit-breaker
* Statistiky
* Metriky
* Dashboardy

# Rozjezd
* MVP pro prodej
* Zavřít Github repo
* Terms of Service, Privacy Policy, Risk Disclosure, Licence - no redistribution -> AI
* Webovky -> AI, okopírovat PumpBot
* Platby -> Stripe
* Licence -> měsíční, půlroční ?, roční ? fluktuace lidí (FOMO: nadšení -> zklamání -> odliv)
  * Ze začátku jen free beta do $20? Expirace v říjnu?

# Marketing
* Postupný - nechci stovky uživatelů najednou
* Medium články, Youtube, TikTok videa o neskutečných pumpech vedoucí k mému řešení -> web
* Sdílet na Medium, Reddit, Stackoverflow, X, FB, Instagram, Youtube, TikTok...
  * Zaplatit outsource k šíření?
  * Nejen vlastní vlákna, ale reagovat i na ostatní jako řešení jejich problému
* Reklamy
  * Instagram, Google, FB, X, Telegram
* Poslat přímou zprávu členům PumpBot TG chatu
  * Ale ať si mě nespojí v PumpBot či Crypticorn TG nebo Discord kanálu -> 2 účty? Alias?
* Recenze knih na Medium a sdílet v Amazon hodnocení
* Affiliate links na burzy a jiné nástroje (TradingView, Glassnode ...)
* Kanály
  * Medium
  * YouTube
  * TikTok
  * Discord
  * Telegram
  * Facebook
  * Instagram
  * X
  * Minimálně 1x týdně nějaký příspěvek, i třeba jen přesdílení něčeho zajímavého
  * Sdílet šílené listing pumpy - X-násobek -> vyvolat FOMO
    * Nejdřív jen z burzy
    * Potom i vlastní profit, pokud bude
* Affiliate program pro bota

# Příbuzné služby (n. v botovi)
* Copy trading na MEXC na nových listing
* Listing signály s analýzou
* Backtesting (data)
* Forward testing ?
* Charts na sek intervalech
* AI asistent