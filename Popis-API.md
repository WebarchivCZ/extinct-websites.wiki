Při dotazování API http://url-aplikace/api/v2/ lze využít následující parametry:

* **kat** - zobrazí URL pouze ze zadané kategorie
* **search** - lze zadat text, který obsahuje hledaná doména
* **limit** - nastavuje počet zobrazených záznamů (default 100, omezeno na 5000)
* **page** - stránkování - udává kolikátou stránku má vrátit (např. 5 při limitu l00 zobrazí záznamy od 501 do 600)
* **filter** - omezí zobrazení webů dle jejich dostupnosti:
   * **dead** - zobrazí pouze mrtvé weby
   * **live** zobrazí pouze živé weby
   * **unknown** zobrazí pouze weby u kterých nelze určit, zda žijí
* **dateFrom** - weby označené jako mrtvé od data
* **dateTo** - weby označené jako mrtvé do data
* **type** - omezí zobrazení údajů (umožňuje rychlejší načítání dat):
   * **app** - nezobrazuje data - harvest_metadata, seeds_report whois, page_data
   * **url** - pouze seznam URL adres
* **order** - možnost řazení dat - možné parametry:
   * **url** - dle názvu URL
   * **checkTime** - dle data poslední kontroly
   * **deadTime** - dle data úmrtí
   * **index** - dle hodnoty indexu úmrtí 
   * **id** - dle přidání do DB
* **orderReverse** - pokud je _true_ - otočí řazení výsledků


--

Např. 
```
/api/v2/?page=0&limit=15&kat=whitelist&search=.cz&filter=dead&dateFrom=2022-09-01&dateTo=2023-06-30
```
Zobrazí maximálně _15_ záznamů z kategorie _whitelist_ s _cz_ koncovkou, které jsou označené jako mrtvé v období od _2022-09-01_ do _2023-06-30_

