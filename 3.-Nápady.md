# Arbitrage
* ~~Futures cross-exchange arbitrage~~
  * ~~Rozdíl mezi futures mezi burzami může udávat směr?~~ - nefunguje
* Nástroj pro monitoring spot / futures (/ options) trhů v rámci jedné burzy, ale i cross burzy
  * Stávají se během dne nějaké výkyvy, které je možné využít?
  * Na jedné burze se futures cena výrazněji liší, nejspíš bude mít tendence se vrátit na cenu jako mají ostatní
* Spot / futures, které bleskově uskočí na jednu stranu se má tendence vrátit
  * Např. najít trending futures a otevřít short pozici
* Po novém listingu na více CEX a DEX zároveň
  * ~~Např. MEMHASH rozdíl až 36% mezi MEXC a BitGet po už tři čtvrtě hodiny! Jenže z MEXC ani Kucoin to nemůžu vyzvednout - MEXC má pozastavené výběry na TON síti a Kucoin vůbec nenabízí v drop-downu při výběru!~~
    * Po novém listingu nemají CEX dovolené výběry, až následující den. Asi pravděpodobně, aby zabránili arbitráži. Takže jedině DEX > CEX
* Nový listing na další burze
  * Např. HONEY listing na Kucoin, předtím už se tradoval na spoustě jiných burz, např. MEXC -> Kucoin se dalo udělat až 13% při nákupu na MEXC před zalistováním na Kucoin
  * Binance listing - pozoroval jsem ještě cca 6% rozdíl mezi burzami, dalo by se využít pro arbitrage
* Při identifikaci arbitrage příležitosti, zkontrolovat na daných burzách možnost vkladu a výběru daného tokenu

# Market-making
* Některé tokeny po listování vykazují značnou volatilitu s velkými výkyvy - dalo by se využít?
  * New listing má 0% maker fees na MEXC
* MEXC má 0% maker fees
* Delta-neutral (spot-futures, futures-futures) pozice a vydělávání na odměnách
  * Cenách ze soutěží
  * Distribuci tokenů
  * HB CEX liquidity mining
  * DEX liquidity mining
* Market making na tokenech s velkým spreadem a dostatečnou likviditou (a volatilitou?)
* Market making v rozmezí kombinovaný s dual investment, ByBit Double win či Options straddle a strangle a jiné
* Market making v různých soutěžích a kampaních
  * I vydělat 0 z market making, ale cena z soutěže / kampaně

# Deployment
* ~~Jako aplikace na Android telefony~~

# Dual investment
* Hedging se spot, futures nebo options trading
* Hedging s DI trojúhelníkem (?) - BTC/USDT, ETH/USDT, ETH/BTC

# CEX liquidity mining
* Futures hedging - některé tokeny mají futures na jiné burze
* Bitcoin určuje bear / bull / konsolidaci
* Nabízet novým projektů likviditu - market making za měsíční poplatek třeba $2000
* Hedge s cross-exchange market making nebo arbitráž

# Ostatní
* Pumps - monitorovat order book pro nelikvidní tokeny - neobyklé sell limit orders
  * Může být pump někde obchodován na futures - long/short
* Swing, trade-reversal, pump/dump trading - monitorovat burzy na velké prudké pumps-n-dumps, protože obvykle to aspoň o něco skočí zpátky. Využít perpetuals pro oba směry?
* Momentum day trading - skenování gainers, menší caps $100M - 1B
* Bot na monitorování manipulací trhu (order book)
* SOL pumping - najít adresy, které sledovat
* Chytat dopad ekonomických zpráv
  * Např. úrokové sazby způsobí volatilitu -> chytit pomocí Options straddle
  * Ekonomické zprávy způsobují pohyb BTC, dalo by se to tradovat. Existují kalendáře oznámení
* SOL PumpFun -> MEXC new listing
  * Najdou se i klenoty, např Broccoli, které udělají obrovský skok. Nicméně nenašel jsem žádnou dobrou groupu, která by to reportovala. Stálo by za to udělat analýzu těhle úspěšných tokenů a zkusit takové najít.
* Analyzovat a hledat události, které mají spolehlivý vliv na tokeny (např. Binance (de)listing, ekonomické zprávy atd.)
* Po raketovém změně ceny (hlavně vzrůst) nastává zpravidla přetočení v opačný směr, čehož se dá taky dobře využít
* Využívat neefektivit mezi loans - půjčit si token A za 2% a půjčit ho za 10%
* Sledovat akce top holders (např. TRUMP) a podle toho tradovat
  * Jedná so o lidi z projektu či velmi blízkého okolí, mají více informací a dříve. Prodávají -> nejspíš padne cena, kupují -> cena půjde nejspíš nahoru
* Obchodovat opak než někteří "guru" radí
* Jira addons
  * Configuration-as-code
  * Testing
  * další
* Přeprodej copy trading mezi burzami
* Přeprodej signálů (agregovaných, později validovaných)
  * pump
  * futures
  * PumpBot
  * Crypticorn DEX signály
* Prodej vlastních signálů
  * Listing + analýza tokenů
  * Crypticorn AI dashboard
  * Arbitráž
* TradingView Connector na burzy 
* TradingView signály z futures a pump group (integrace)
* Okopírovat ChainGPT přes ChatGPT (nebo jinou AI)
* Futures signály validovat přes AI -> pak trading či přeprodej