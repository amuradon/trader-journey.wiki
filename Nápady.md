# New listing / delisting
* New listing - vyzkoušet primitivní polomanuální nástroj typu PumpBot
* New futures listing má podobný průběh, ne-li lepší než spot. Zároveň se tam dá použít leverage a short
* ICO, IDO, IEO, Presales
  * Koupit dobré tokeny ještě v presale. Např. teď mám ještě možnost koupit GBCK v presale na Spores za $0,1. Zítra se bude obchodovat na MEXC od 13:00
  * Monitorovat launchpady a nakoupit za lepší ceny, pak dumpnout na CEX
* MEXC Kickstarter / launchpads / pre-market trading
  * Je možné tam ještě získat tokeny za nižší cenu?
* Binance listing
  * Má výrazný vliv na cenu. Pozoroval jsem ještě cca 6% rozdíl mezi burzami, dalo by se využít pro arbitrage
* (?) Token, který je listován na více burzách zároveň má větší pump?
  * Není pravda, např MEMHASH prakticky žádný pump
  * Ale ještě to chce prozkoumat na více datech
* (?) Token listované pouze na MEXC žádné velké výkyvy nemají, např. MEDX~~
  * Není pravda, zrovna MEDX se postupně vyšplhal na pěkných 5x
  * Ale ještě to chce prozkoumat na více datech
* Ohlášení delisting z burzy (hlavně Binance) způsoby krach ceny tokeny o 10 - 40%
  * Nedávné ohlášení delisting z Binance AMB, CLV, STMX, VITE způsobilo okamžitý krach ceny 10 - 40%. Na jiných burzách se obchodují perpetual. Dalo by se to shortnout s 10x leverage
* Některé tokeny po listování vykazují značnou volatilitu s velkými výkyvy - dalo by se využít?
  * New listing má 0% maker fees na MEXC
* Token analýza
  * Blockchain, X (+delta), Telegram (+delta), CMC, CoinGecko, Sentiment, On-chain (holders, transactions (+delta), contract...), kategorie, tým, use case, tokenomics, total supply, ICO, IDO, IEO, presales...
  * Kolik % připraveno na burze na dump, např. VPT 5% z 2 adres na MEXC
* DEX swaps mohou být aktivované pár minut před CEX listing
* Real-time analýza dat (indikátory?, order book, trades, volume) k předpovědi, co se bude dít - up nebo down a přizpůsobení orderů
* Pre-listing analýza tokenu k odhadu průběhu
  * Top 10, 5, 1 holders, total supply, circulating supply, Kickstarter, množství tokenu na burze před listingem, kolik burz listuje zároveň, už se někde obchoduje předtím
* Cloud provider s datacentry v různých lokacích pro umístění agenta blízko burze
  * Jak zjistit, jakého cloud providera používá burza? Např. podle IP?
* Aplikace - běžící server monituríjící nové listingy, programaticky deployuje agenty blízko burze jen na čas listování
  * Programaticky z Javy volat Kurbernetes k deployi podu?
* Použít timing pro trailing TP/SL
  * Čím déle po listování, tím užší. Za pár minut je většinou po všem, nejpozději 30 minut po listingu dojde ke konsolidaci, někdy i za 3 - 5 minut
  

# Arbitrage
* ~~Futures cross-exchange arbitrage~~
  * ~~Rozdíl mezi futures mezi burzami může udávat směr?~~ - nefunguje
* Nástroj pro monitoring spot / futures (/ options) trhů v rámci jedné burzy, ale i cross burzy
  * Stávají se během dne nějaké výkyvy, které je možné využít?
  * Na jedné burze se futures cena výrazněji liší, nejspíš bude mít tendence se vrátit na cenu jako mají ostatní
* Spot / futures, které bleskově uskočí na jednu stranu se má tendence vrátit
  * Např. najít trending futures a otevřít short pozici
* Po novém listingu na více CEX a DEX
  * ~~Např. MEMHASH rozdíl až 36% mezi MEXC a BitGet po už tři čtvrtě hodiny! Jenže z MEXC ani Kucoin to nemůžu vyzvednout - MEXC má pozastavené výběry na TON síti a Kucoin vůbec nenabízí v drop-downu při výběru!~~
    * Po novém listingu nemají CEX dovolené výběry, až následující den. Asi pravděpodobně, aby zabránili arbitráži. Takže jedině DEX > CEX
* Při identifikaci arbitrage příležitosti, zkontrolovat na daných burzách možnost vkladu a výběru daného tokenu

# Ostatní

* CEX liquidity mining
  * ~~existuje někde futures, že bych to mohl hedgovat?~~ - Nikde neexistují futures - FINC, VERSE, WOD, XCAD
  * ~~Bitcoin ukazuje směr s předstihem?~~ - Prakticky vůbec
* Dual investment - hedging s futures nebo options
* SOL pumping - najít adresy, které sledovat
* Chytat dopad ekonomických zpráv
  * Např. úrokové sazby způsobí volatilitu -> chytit pomocí Options straddle
* SOL PumpFun -> MEXC new listing
  * Najdou se i klenoty, např Broccoli, které udělají obrovský skok. Nicméně nenašel jsem žádnou dobrou groupu, která by to reportovala. Stálo by za to udělat analýzu těhle úspěšných tokenů a zkusit takové najít.
* Market making na tokenech s velkým spreadem a dostatečnou likviditou (a volatilitou?)
* Analyzovat a hledat události, které mají spolehlivý vliv na tokeny (např. Binance (de)listing, ekonomické zprávy atd.)
* Po raketovém změně ceny (hlavně vzrůst) nastává zpravidla přetočení v opačný směr, čehož se dá taky dobře využít