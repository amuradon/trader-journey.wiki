# New listing / delisting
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
* Nejtradovat 1. minutu, ale až > 10 min., > 1h?
* Jiné burzy nefalšují tolik listing cenu jako MEXC?
* Ohlášení (de)listing má nějaký vliv na cenu na jiné burze, např. MEXC?
* X, Telegram, Discord a jiné zprávy tokeny mají vliv na cenu?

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
* Swing, trade-reversal, pump/dump trading - monitorovat burzy na velké prudké pumps-n-dumps, protože obvykle to aspoň o něco skočí zpátky. Využít perpetuals pro oba směry?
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