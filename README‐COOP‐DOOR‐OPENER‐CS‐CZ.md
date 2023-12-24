# Firmware: Otevírání dvířek kurníku

Jednotka slouží k automatickému otevírání a zavírání dvířek kurníku. Lze k ní připojit jeden motor (12 V, max. 1,6 A) a dva koncové spínače. Následně stačí nastavit čas otevření a čas zavření nebo hodnotu senzoru intenzity světla a jednotka začne dvířka automaticky ovládat. 

## Nastavení

- Režim ovládání dle intenzity světla a/nebo času
- nastavení času ručně nebo z internetu (tedy i nastavení WiFi), v budoucnu bychom mohli sbírat data.
- čas otevření, výchozí 6:00
- čas zavření, výchozí 19:00
- intenzita světla pro sepnutí, surová hodnota z ADC
- možnost provozu bez koncových spínačů (výchozí nastavení: vypnuto).
- hodnota limitního proudu (výchozí 1 200 mA). Limitní proud by měl být taková hodnota, které motor dosáhne pouze v plném zatížení, když se zastaví. Rozsah 1–1600 mA.
- Nastavení rychlosti motoru – hodnota od 1 do 100 %, regulace pomocí PWM. Výchozí hodnota 100 %. Frekvenci PWM navrhuji dát statickou (nenastavitelnou), např. 500 Hz.

## Servisní mód

- Pro snadné první spuštění a údržbu má uživatel možnost dvířka ručně otevřít nebo zavřít. Tak si ověří, že se motor otáčí správným směrem a má správně zapojené koncové spínače. 
- Zobrazení stavu koncových spínačů
- Zobrazení hodnoty intenzity světla (surová hodnota z ADC)

## Další funkce

- Nastavené hodnoty jsou uložené i po odpojení napájení
- Jednotka pozná, že motor odebíral limitní proud po dobu např. 10 ms (toto určíme při testování) a automaticky zastaví pohyb. Pokud je zapnutý provoz bez koncových spínačů, je tento stav považován za dosažení koncové polohy. Pokud je vypnutý provoz bez koncových spínačů, je tento stav vyhodnocen jako chyba a na displeji se zobrazí varování, že tento stav nastal. 

## Info o HW a FW

Jednotka bude obsahovat info o verzi HW a FW.