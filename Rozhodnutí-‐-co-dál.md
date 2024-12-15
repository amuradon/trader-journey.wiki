# Background
Za poslední měsíc a půl (dnes 15. 12. 2024) jsem těch instrumentů prozkoumal a vyzkoušel spousty a myslím si, že může udělat informované závěry a tím se rozhodnout, jakou cestou půjdu, protože na všechny najednou se soustředit nemůžu. Musím si zvolit jednu, max dvě. 

# Požadavky
* Snadno automatizovatelné
* Realizovatelné do 2 týdnů
* Vydělá $2000 měsíčně
* Spolehlivost
* Backtesting
* Forwardtesting

# Rozhodnutí
Rozhodl jsem se HODLovat BTC a ISO 20022 tokeny, ale zároveň využívat signály, které minimálně v případě Wolfx mám ověřené, že fungují a dokážou generovat celkem zajímavé zisky. Našel jsem i https://digileak.org/ , které Johannes z PumpBot ukradl a sprostě je přeprodává https://pump-bot.com/premium-crypto-signals-leaked-crypto-telegram/. To, co jsem chtěl dělat já 😄 A zároveň s tím se učit Futures trading.


# Možnosti

## ~~Dual Investment~~
* (-) Těžko automatizovatelné (nejsou REST API) a logika složitá (oscilace okolo Target Price, předvídat trh)
* (-) Nerealizovatelné do 2 týdnů
* (+) Měsíční ROI cca 30%, může to vydělat $2000
* (-) Nespolehlivé
* (-) Nelze backtesting - nejsou historická data
* (-) Složitý forwardtesting - implementovat sám

Problém je tady testování. Backtesting nelze vůbec, forwardtesting při nízkých částkách jedině. Navíc tady narážím na problém s automatizací, ten bot by prakticky musel umět tradovat. Ale pak už se otevírá otázka, proč se Dual Investmentem potom vůbec zabývat. Obsahuje větší riziko, které nejsou snadno řešitelná, např. úplná absence REST API na ByBit, který má největší rates.

## ~~Liquidity mining / yield farming~~
* (-) Sice automatizovatelné, ale logika složitá (přelévání tokenů podle pohybu trhu, předvídat trh)
* (-) Nerealizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60%, může to vydělat $2000
* (-) Nespolehlivé
* (-) Nelze backtesting - nejsou historická data
* (-) Složitý forwardtesting - implementovat sám
* (-) Impermanent loss

Dost podobné DI. Problém je tady testování a impermanent loss. Backtesting nelze vůbec, forwardtesting při nízkých částkách jedině. Navíc tady narážím na problém s automatizací, ten bot by prakticky musel umět tradovat. Ale pak už se otevírá otázka, proč se tím potom vůbec zabývat. Obsahuje větší riziko, které nejsou snadno řešitelná a všechno bych si asi musel naprogramovat sám.

## ~~Options trading (straddle)~~
* (-) Sice automatizovatelné, ale potřeba implementovat sám a předvídat trh
* (-) Nerealizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60% ?, může to vydělat $2000
* (+) Spolehlivé
* (-) Složitý backtesting - historická data jsou, ale asi implementovat sám
* (-) Možný forwardtesting - implementovat sám, ByBit demo trading
* (-) Malé pokrytí tokenů

Nevím, jestli vůbec existuje nějaký tooling na Options trading. V drtivé většině jsem viděl spot a futures, tudíž všechno bych si musel naimplementovat sám, s tím, že by ten bot musel umět předvídat trh, tzn. tradovat. Takže opět, proč se tím zabývat.

## Futures trading
* (+) Automatizovatelné (existují boti)
* (+) Realizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60%, může to vydělat $2000
* (+) Spolehlivé
* (+) Backtesting
* (+) Forwardtesting
* (+) Dostatečné pokrytí tokenů
* (+) Snadno real-time (AI) analýza a přizpůsobení

## ~~Spot trading~~
* (+) Automatizovatelné (existují boti)
* (+) Realizovatelné do 2 týdnů
* (-) Nízké měsíční ROI, těžko $2000 - obzvláště v bear marketu
* (-) Nespolehlivé
* (+) Backtesting
* (+) Forwardtesting
* (+) Největší pokrytí tokenů
* (+) Snadno real-time (AI) analýza a přizpůsobení

## Signals
* (+) Snadno automatizovatelné (existují boti)
* (+) Realizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60%, může to vydělat $2000
* (+) Spolehlivé
* (+) Backtesting
* (+) Forwardtesting
* (+) Dostatečné pokrytí tokenů
* (-) Nelze snadno real-time (AI) analýza a přizpůsobení

## ~~Copy trading~~
* (+) Snadno automatizovatelné (existují boti)
* (+) Realizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60%, může to vydělat $2000
* (-) Může být spolehlivé - nutno vybrat spolehlivého mastera
* (-) Velké riziko
** často nepoužívají stop loss
** důvěřovat jim, že nezmění strategii
* (-) Nelze backtestovat vlastní nastavení
* (-) Nelze forwardtesting vlastní nastavení
* (+) Dostatečné pokrytí tokenů
* (-) Poplatek z každého tradu

V porovnání se Signály to má obrovské nevýhody, ale prakticky žádné výhody, ani větší ROI. Takže nevidím důvod proč se tím vůbec zabývat.

## HODL
* (+) Není třeba automatizovat, případně DCA či Grid bot
* (+) Realizovatelné do 2 týdnů
* (-) Proměnlivé měsíční ROI - dlouhodobá investice
* (+) Spolehlivé
* (+) Není třeba backtestovat
* (+) Není třeba forwardtestovat
* (+) Dostatečné pokrytí tokenů 

## ~~Price betting~~
* (-) Asi nelze automatizovat - subgraph je čte data, předvídat trh
* (-) Nerealizovatelné do 2 týdnů
* (+) Měsíční ROI cca 60%, může to vydělat $2000
* (-) Spolehlivé
* (-) Nelze Backtesting
* (-) Nelze Forwardtesting
* (-) Nedostatečné pokrytí tokenů
* (-) Nelze snadno real-time (AI) analýza a přizpůsobení
* (-) Neefektivní risk management

V porovnání s Futures trading je to absolutní nesmysl. Má to několik nevýhod navíc a tím i rizik, která nejde efektivně manažovat, např. lock-in prostředků na 5 - 10 minut, nelze reagovat hned, žádný stop-loss, take-profit, R okolo 1 spíše 0,7.