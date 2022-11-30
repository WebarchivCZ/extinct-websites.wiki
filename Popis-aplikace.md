## Workflow

![image](https://user-images.githubusercontent.com/62152053/204602276-1c653455-47d9-4af9-9773-00b784000916.png)



Do aplikace Extinct Websites jsou vkládány zdroje – webové adresy ke kontrole. Výsledky jsou založené na průběžném zachycování stavových kódů, případně metadat a jejich porovnávání v čase. Na základě rozdílů mezi porovnávanými údaji jsou určeny další kroky – zdroj je ve výsledku označen za živý (stavové kódy ani metadata se nemění, lze tedy předpokládat, že stále existuje na živém webu a obsah zůstává stejný), za mrtvý (opakující se stavový kód indikuje, že zdroj nenese žádný obsah) nebo je předložen k manuální kontrole kurátorovi (změnil se obsah, vydavatel nebo nelze jednoznačně určit důvod změny stavových kódů, příp. metadat). K porovnávání dochází na základě informací získaných při sklizni živých webů, a to od prvního vložení zdroje do aplikace (skript WebBeat) nebo porovnáváním údajů z logů webů sklizených v minulosti (skript Logparser). 

Automatický proces ověřování začíná vždy detekcí stavových kódů. Stavový kód, který je součástí hlavičky odpovědi serveru na požadavek, upřesňuje, jak byla odpověď serverem zpracována – jestli byl vyřízen kladně, záporně, nebo zda došlo k chybě. Aplikace detekuje šest typů stavových kódů: 1xx (Informational response), 2xx (Successful), 3xx (Redirection), 4xx (Client Error), 5xx (Server Error) a tzv. kódy Heritrixu, což jsou kódy vypovídající o chybách sklízení webu pomocí crawleru Heritrix.
Podrobný popis stavových kódů: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes (živý web) http://crawler.archive.org/articles/user_manual/glossary.html (kódy Heritrixu).
Workflow pracuje s dvěma skupinami stavových kódů, přičemž každá skupina podléhá jinému scénáři.  Do první skupiny patří stavové kódy 4xx, 5xx a kódy Heritrixu, do druhé stavové kódy 2xx, 3xx a 1xx. Podle toho, do které skupiny stavový kód patří, se odvíjí další kroky. Abychom předešli situacím, kdy se na webu děje údržba, či má výpadek, stanovili jsme rozhodovací limit  porovnání třech záchytů stavových kódů po sobě.

### 1. skupina 
(stavové kódy 4xx, 5xx + chybové kódy Heritrixu)

* Pokud aplikace hlásí hlásí stejný kód při třech dotazech za sebou, přiřadí webu stav mrtvý web, zaznamená chybový kód a datum zjištění zániku webu. 
* Pokud aplikace při třech po sobě jdoucích dotazech zaznamená rozdílné údaje, předloží je uživateli k manuální kontrole.

### 2. skupina 
(stavové kódy 2xx, 3xx, 1xx)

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
 
 
* Pokud web získá dle indexu mrtvosti 0-50 je označen stavem „živý web“
* Pokud web získá dle indexu mrtvosti více než 50 je označen stavem „ke kontrole”
* Pokud web získá dle indexu mrtvosti více než 100 je označen stavem „mrtvý web“
* Pokud nejsou k dispozici žádná metadata, je zdroj uložen jako živý, ale je zaznačeno nedostupnost metadat.
 
 


Cílem aplikace je pomoci kurátorům zefektivnit dohled nad sklizenými zdroji, zaznamenávat změny stavových kódu a metadat, které by mohly indikovat změny obsahu webu a vytipované zdroje předložit ke kontrole. Tam, kde manuální kontrola není potřeba, získají zdroje stav automaticky. Doposud byla kontrola možná pouze na základě manuální činnosti kurátora, přičemž při velkém objemu dat, která jsou velmi nestabilní, ji lze provádět jen velmi omezeně. V proměnlivém online prostředí webové stránky nejen zanikají, mohou být také po čase znovu obnoveny, ať už se stejným nebo zcela jiným obsahem. Dostupnost webů ovlivňuje mnoho specifických faktorů, k nimž patří například i různé dočasné technické problémy, které mohou výsledky do jisté míry zkreslovat (server error apod.). V řadě případů je proto nezbytné zhodnocení stavu webu kurátorem. Scénáře mohou být na základě uživatelské zkušenosti dále precizovány.


## Uživatelské rozhraní

Rozhraní umožňuje kurátorům používat aplikaci (spouštět automatické procesy ověřování stavových kódů a metadat, organizovat vložené zdroje) a interpretovat výsledky kontroly. Zahrnuje řadu filtrů, které práci s aplikací usnadňují. 



<img width="1271" alt="Snímek obrazovky 2022-11-30 v 14 57 45" src="https://user-images.githubusercontent.com/62152053/204817422-42c3f1d3-73a4-4895-aa1b-98d796c46a16.png">



### Kategorie 

V horní části rozhraní jsou umístěny kategorie, do nichž uživatelé aplikace mohou zdroje přiřazovat - na základě typu zdrojů (např. blogy), tématu atd. Kategorie Vše zahrnuje všechny weby, které jsou do aplikace vloženy.
Horní lišta

V horní liště tabulky se nalézá pět polí:

* Vyhledat dle URL – pole, které umožňuje vyhledávat ze všech vložených adres
* rozbalovací okno (vlevo) umožňuje vylistovat zdroje stavů
> * VŠE – všechny vložené webové stránky
> * Mrtvé weby – weby, které aplikace nebo kurátor identifikuje jako „mrtvé“, tj. webový zdroj zanikne, ocitne se bez obsahu, anebo obsah změní
> * Ke kontrole – weby, které aplikace předloží na základě automatizovaných procesů ke kontrole
> * Živé weby –  weby, které aplikace nebo kurátor identifikuje jako„živé“”, obsah webu se nezměnil a stavový kód odpovídá živému webu
> * filtrovat podle data – hledání prostřednictvím kalendáře, umožňuje nastavit hledání mrtvého webu v rozmezí od/do
* rozbalovací okno (vpravo) – umožňuje definovat počet webů/položek pro zobrazení na stránce (15, 30, 50, 100, 300, 500, 1000 položek)
* číselná osa vpravo – umožňuje listování tabulkou


**Info**

<img width="122" alt="Snímek obrazovky 2022-11-30 v 14 56 58" src="https://user-images.githubusercontent.com/62152053/204816804-002676a1-d73c-464c-9bb1-1ae33edf5824.png">

**Harvest data**

technická a administrativní metadata získaná ze zdrojového kódu na živém webu prostřednictvím skriptu WebBeat, v případě archivních kopií na základě skriptu Logparser
 
<img width="115" alt="Snímek obrazovky 2022-11-30 v 14 57 06" src="https://user-images.githubusercontent.com/62152053/204816881-90d50646-1f21-4585-9c5b-33bea06da536.png">

**Page data**

obsahová metadata ze zdrojového kódu na živém webu pořízené skriptem WebBeat (např. názvy, autoři, klíčová slova)
 
<img width="111" alt="Snímek obrazovky 2022-11-30 v 14 57 16" src="https://user-images.githubusercontent.com/62152053/204817154-bfd8738b-2173-4f66-8668-4c326ff6bf13.png">

**Whois**

metadata stažená z databáze Whois

<img width="128" alt="Snímek obrazovky 2022-11-30 v 14 57 24" src="https://user-images.githubusercontent.com/62152053/204817131-ba67445a-9281-4342-ac7c-8880f6f98cd1.png">

**Webarchiv**

odkaz na archivní kopii webu ve [Webarchivu Národní knihovny ČR](https://www.webarchiv.cz/)

**Poslední kontrola**

datum, kdy byl upraven stav – buď aplikací na základě automatizovaného procesu nebo manuálně kurátorem

**Stav** 

existují tři stavy zdrojů:

<img width="95" alt="Snímek obrazovky 2022-11-30 v 15 14 09" src="https://user-images.githubusercontent.com/62152053/204818876-02b48b6a-1084-4de7-8026-7b33a8d77a46.png">

**Živý web** - web, který aplikace nebo kurátor identifikuje jako „živý“, obsah webu se nezměnil

<img width="108" alt="Snímek obrazovky 2022-11-30 v 15 14 57" src="https://user-images.githubusercontent.com/62152053/204819024-e455235c-4ea5-4ea7-bb6a-1544b5630a94.png">

**Mrtvý web** - web, který aplikace nebo kurátor identifikuje jako „mrtvý“, bez obsahu

<img width="126" alt="Snímek obrazovky 2022-11-30 v 15 14 23" src="https://user-images.githubusercontent.com/62152053/204819002-2491f56d-9b0a-4026-a42e-c28a3f382140.png">

**Ke kontrole** - web, které aplikace předloží na základě automatizovaných procesů k manuální kontrole

Po umístění kurzoru na ikonu lze web označit za mrtvý nebo za živý (Označení mrtvého webu)

<img width="564" alt="Snímek obrazovky 2022-11-30 v 15 18 27" src="https://user-images.githubusercontent.com/62152053/204819815-a2340f46-e0f5-4143-9750-de790d42f5ac.png">
<img width="563" alt="Snímek obrazovky 2022-11-30 v 15 18 17" src="https://user-images.githubusercontent.com/62152053/204819827-2adff9f5-320a-4ddb-a55e-5cb24ff07ec7.png">


**Datum úmrtí** 

datum, kdy byl zjištěn zánik webu. Aplikace nebo kurátor web identifikuje jako „mrtvý“, bez obsahu

<img width="141" alt="Snímek obrazovky 2022-11-30 v 15 19 57" src="https://user-images.githubusercontent.com/62152053/204819949-1b7de468-dd64-45c7-941d-c44ae3a0fa27.png">

**Ověřit**

Ověření dostupnosti webu – po stisknutí ikony se zobrazí pole s informacemi o stavech, a meta datovém porovnání. Výpis zahrnuje informace jako je URL adresa, informace o stavu webu, o tom, zda je nutné web zkontrolovat kurátorem, počet přesměrování nebo počet přesměrování na jinou doménu. 

Stiskem tlačítka Ověřit kurátor manuálně spouští proces ověřování zdroje ad. workflow. Součástí automatizovaného procesu je také spuštění posouzení zdroje dle tzv. Indexu úmrtí ad. tabulka výše.

<img width="281" alt="Snímek obrazovky 2022-11-30 v 15 33 44" src="https://user-images.githubusercontent.com/62152053/204823513-3be30a8a-f150-406d-99e5-1eb01a7841fd.png">




**Dolní lišta**

* **Vybrané**

> * **Odstranit** – pole umožňuje odstranit vybrané weby z databáze 

> * **Zařadit do kategorie** – zdroj lze přiřadit k již existující kategorii (viz seznam v horní části rozhraní) nebo vytvořit kategorii novou 

> * **Odstranit z kategorie** – pole umožňuje odstranit vybrané weby z konkrétní kategorie, pokud jsou zvoleny všechny položky, kategorie zanikne

> * **Označit za mrtvé/živé** – zvolený web lze označit za živý nebo mrtvý

* **Zobrazit data jako JSON** – funkce umožňuje export dat v strojově čitelném formátu JSON. Do JSONu jsou převedena vždy data zdrojů vylisovaných na stránce pomocí různých filtrů

## Definice pojmů

Terminologie vztahující se k archivaci webu je popsána zde: https://www.webarchiv.cz/cs/terminologie.
Technická a administrativní metadata, s nimiž Webarchiv NK ČR pracuje, jsou popsána v Metodice pro tvorbu, uložení a zpřístupnění technických a administrativních metadat z webového archivu, dostupné zde: http://invenio.nusl.cz/record/432325.

## Zodpovědnost

Za vývoj aplikace odpovídá Národní knihovna, [Odbor digitálních fondů](https://www.nkp.cz/o-knihovne/zakladni-informace/zakladni-dokumenty/vizitky/digi-ochrana), konkrétně [Oddělení archivace webu](https://www.nkp.cz/o-knihovne/zakladni-informace/zakladni-dokumenty/vizitky/digi-ochrana1), vývoj probíhá v součinnosti s [Odborem ICT](https://text.nkp.cz/o-knihovne/zakladni-informace/zakladni-dokumenty/vizitky/odbor-infra). S doplňujícími dotazy se lze obracet na webarchiv@nkp.cz.

## Vývojářská dokumentace

Systémové požadavky:
Operační systém Linux
Webový server Apache 2
PHP 7 (podpora php-json)
Databáze MySQL v8
Python 3.9+

## Instalace

* Zazipovanou aplikaci (extinctWebsitesApp.zip) stačí rozbalit do adresáře, kam je nakonfigurován webový server (nejčastěji /var/www)
* Dále je potřeba nahrát všechny PHP skripty ze složky server do stejného webového adresáře
* V MySQL je potřeba vytvořit novou databázi a naiportovat soubor “extinctWebsites.sql”
* Přihlašovací údaje je třeba vyplnit v PHP skriptu “connect.php” a nahrát ho do hlavního webového adresáře
* Automatické spouštění ověřování živosti webů lze cronem - např.:
*  *      4       *       *       *       /usr/bin/php /var/www/autocheck/checkAll.php &> /dev/null




## Autoři 

Petra Habětínová, Marie Haškovcová, Jan Holomek, Luboš Svoboda, Zdenko Vozár

_Realizováno v rámci institucionálního výzkumu Národní knihovny České republiky financovaného Ministerstvem kultury ČR v rámci Dlouhodobého koncepčního rozvoje výzkumné organizace._
