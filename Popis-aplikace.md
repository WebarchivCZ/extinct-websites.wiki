## Workflow

![image](https://user-images.githubusercontent.com/62152053/204594070-a69f8a71-e396-4af5-87bc-6411a8197e73.png)

Do aplikace Extinct Websites jsou vkládány zdroje – webové adresy ke kontrole. Výsledky jsou založené na průběžném zachycování stavových kódů, případně metadat a jejich porovnávání v čase. Na základě rozdílů mezi porovnávanými údaji jsou určeny další kroky – zdroj je ve výsledku označen za živý (stavové kódy ani metadata se nemění, lze tedy předpokládat, že stále existuje na živém webu a obsah zůstává stejný), za mrtvý (opakující se stavový kód indikuje, že zdroj nenese žádný obsah) nebo je předložen k manuální kontrole kurátorovi (změnil se obsah, vydavatel nebo nelze jednoznačně určit důvod změny stavových kódů, příp. metadat). K porovnávání dochází na základě informací získaných při sklizni živých webů, a to od prvního vložení zdroje do aplikace (skript WebBeat) nebo porovnáváním údajů z logů webů sklizených v minulosti (skript Logparser). 

Automatický proces ověřování začíná vždy detekcí stavových kódů. Stavový kód, který je součástí hlavičky odpovědi serveru na požadavek, upřesňuje, jak byla odpověď serverem zpracována – jestli byl vyřízen kladně, záporně, nebo zda došlo k chybě. Aplikace detekuje šest typů stavových kódů: 1xx (Informational response), 2xx (Successful), 3xx (Redirection), 4xx (Client Error), 5xx (Server Error) a tzv. kódy Heritrixu, což jsou kódy vypovídající o chybách sklízení webu pomocí crawleru Heritrix.
Podrobný popis stavových kódů: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes (živý web) http://crawler.archive.org/articles/user_manual/glossary.html (kódy Heritrixu).
Workflow pracuje s dvěma skupinami stavových kódů, přičemž každá skupina podléhá jinému scénáři.  Do první skupiny patří stavové kódy 4xx, 5xx a kódy Heritrixu, do druhé stavové kódy 2xx, 3xx a 1xx. Podle toho, do které skupiny stavový kód patří, se odvíjí další kroky. Abychom předešli situacím, kdy se na webu děje údržba, či má výpadek, stanovili jsme rozhodovací limit  porovnání třech záchytů stavových kódů po sobě.

### První skupina (stavové kódy 4xx, 5xx + chybové kódy Heritrixu)

* Pokud aplikace hlásí hlásí stejný kód při třech dotazech za sebou, přiřadí webu stav mrtvý web, zaznamená chybový kód a datum zjištění zániku webu. 
* Pokud aplikace při třech po sobě jdoucích dotazech zaznamená rozdílné údaje, předloží je uživateli k manuální kontrole.

### Druhá skupina (stavové kódy 2xx, 3xx, 1xx)
Aplikace zaznamená počet přesměrování a srovnává obsahová metadata - metadata získaná při sklizni a metadata získaná z databáze [whois](https://www.nic.cz/whois/), která slouží k evidenci údajů o majitelích internetových domén a IP adres, dle tzv. indexu mrtvosti. 
 
 

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-3a94c874-7fff-ed51-f478-fd1cfe23388e"><p dir="ltr" style="line-height:1.5;text-align: justify;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;padding:6pt 0pt 0pt 0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

  | Index mrtvosti |  
-- | -- | --
Přesměrování na jinou doménu | 50 |  
Každé přesměrování | 5 | (přírůstek za každou rozdílnou hodnotu)
Page data – H1 | 70 | (maximální scóre – procentuálně)
Page data – H2 | 60 | (maximální scóre – procentuálně)
Page data – autor | 40 | (maximální scóre – procentuálně)
Page data – popisek | 20 | (maximální scóre – procentuálně)
Page data – klíčová slova | 30 | (maximální scóre – procentuálně)
Page data – ostatní | 5 | (maximální scóre – procentuálně)
Whois | 5 | (přírůstek za každou rozdílnou hodnotu)

</div><p dir="ltr" style="line-height:1.5;text-align: justify;background-color:#ffffff;margin-top:18pt;margin-bottom:12pt;">&nbsp;</p></b><br class="Apple-interchange-newline">
 

 
 
* Pokud web získá dle indexu mrtvosti 0-50% je označen stavem „živý web“
* Pokud web získá dle indexu mrtvosti více než 50% je označen stavem „ke kontrole”
* Pokud web získá dle indexu mrtvosti více než 100% je označen stavem „mrtvý web“
* Pokud nejsou k dispozici žádná metadata, je zdroj uložen jako živý, ale je zaznačeno nedostupnost metadat.
 
 


Cílem aplikace je pomoci kurátorům zefektivnit dohled nad sklizenými zdroji, zaznamenávat změny stavových kódu a metadat, které by mohly indikovat změny obsahu webu a vytipované zdroje předložit ke kontrole. Tam, kde manuální kontrola není potřeba, získají zdroje stav automaticky. Doposud byla kontrola možná pouze na základě manuální činnosti kurátora, přičemž při velkém objemu dat, která jsou velmi nestabilní, ji lze provádět jen velmi omezeně. V proměnlivém online prostředí webové stránky nejen zanikají, mohou být také po čase znovu obnoveny, ať už se stejným nebo zcela jiným obsahem. Dostupnost webů ovlivňuje mnoho specifických faktorů, k nimž patří například i různé dočasné technické problémy, které mohou výsledky do jisté míry zkreslovat (server error apod.). V řadě případů je proto nezbytné zhodnocení stavu webu kurátorem. Scénáře mohou být na základě uživatelské zkušenosti dále precizovány.


## Uživatelské rozhraní

Rozhraní umožňuje kurátorům používat aplikaci (spouštět automatické procesy ověřování stavových kódů a metadat, organizovat vložené zdroje) a interpretovat výsledky kontroly. Zahrnuje řadu filtrů, které práci s aplikací usnadňují. 
