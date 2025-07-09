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

# Hypotézy
* Co způsobuje, že některé tokeny vyletí, jiné ne?
  * Např. ICED 5.7.2025 až 10000x, ale to mohla být anomálie, spíš ověřovat reálnější jako 2 - 5x
  * Nějaká pozitivní zpráva uvolněna těsně před nebo po listingu
* ICO, IDO, IEO, Presales
  * Koupit dobré tokeny ještě v presale. Např. teď mám ještě možnost koupit GBCK v presale na Spores za $0,1. Zítra se bude obchodovat na MEXC od 13:00
  * Monitorovat launchpady a nakoupit za lepší ceny, pak dumpnout na CEX
* MEXC Kickstarter / launchpads / pre-market trading
  * Je možné tam ještě získat tokeny za nižší cenu?
* (?) Token, který je listován na více burzách zároveň má větší pump?
  * Není pravda, např MEMHASH prakticky žádný pump
  * Ale ještě to chce prozkoumat na více datech
* (?) Token listované pouze na MEXC žádné velké výkyvy nemají, např. MEDX~~
  * Není pravda, zrovna MEDX se postupně vyšplhal na pěkných 5x
  * Ale ještě to chce prozkoumat na více datech
* DEX swaps mohou být aktivované pár minut před CEX listing
* Pozastavení tradování na CEX -> způsobí propad ceny? -> perp short?
* Post=listing tradování - je tam nějaký typický vzorec, který by se dal využít?
  * Např. market making, protože mají větší spread a na MEXC 0% fees
* Futures listing
* Post-listing position - koupit a držet, hlídat stop loss
  * Spousty tokenů vyleze postupně opravu vysoko, obzvlášť v bull marketu (fear/greed sentiment?)
  * Pokud dokážu koupit token opravdu za nízkou cenu (např. umístění agenta na Akamai cloud, kde je MEXC), můžu půlku prodat jako new listing trade a druhou půlku držet, kam až token vyleze
* Má čas zalistování nějaký vliv na průběh?
* Dynamicky počítat velikost buy orderu podle volume v order book
* Netradovat 1. minutu, ale až > 10 min., > 1h?
* Jiné burzy nefalšují tolik listing cenu jako MEXC?
* Ohlášení (de)listing má nějaký vliv na cenu na jiné burze, např. MEXC? V čas ohlášení, ne listingu
* X, Telegram, Discord a jiné zprávy tokeny mají vliv na cenu?
* Má vliv?
  * Fear x Greed
  * Bitcoin run
  * Ekonomické zprávy
  * Geopolitická situace, zprávy
* Změny a jejich frekvence v order book či tradech (L2) může signalizovat budoucí průběh?
* 