Pomocí skriptu v _/opt/importUrlList.sh_ lze naimportovat seznam libovolných URL z API (musí být textový seznam).

Ve skriptu lze nakonfigurovat proměnné:
* group - nastaví název skupiny do které se nové URL naimportují (lze ponechat prázdné)
* source - Adresa API ze které se čerpají importované adresy



--

Pomocí crona lze takto nastavit např. měsíční sklízení z Whitelistu seederu:
```
0 4 5 * * /opt/importUrlList.sh

```