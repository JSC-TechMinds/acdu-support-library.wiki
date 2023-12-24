# Firmware: Liquid refill

Jednotka umožňuje automaticky doplňovat vodu v nádrži a nebo ji naopak vyčerpávat, a to buď pomocí čerpadla nebo ventilu.

## Potřebné komponenty

Kromě samotné jednotky ACDU budete potřebovat ještě tyto komponenty:

- Zdroj 12 V DC, který bude napájet jak jednotku, tak připojenou zátěž (ventil, čerpadlo, relé, ...)
- Ventil, čerpadlo, relé ap.
- Plovákové spínače pro určení min. a max. hladiny
- (volitelné) Krabička s vývodkou

## Zapojení

- Svorky – a + : Napájení, zdroj 12 V DC
- Svorka M: DC zátěž – čerpadlo, ventil, relé, stykač ap. Max. příkon zátěže je 18 W. U čerpadla je nutno pohlídat směr otáčení DC motoru a připadně prohodit vodiče (změnit polaritu).
  - Pro zátěž se jmenovitým napětím jiným než 12 V DC nebo příkonem více jak 18 W použijte pomocné relé.
- Svorka SW1: Plovákový nebo jiný spínač, který určuje max. hladinu (pro vyčerpávání min. hladinu).
- Svorka SW2: Plovákový nebo jiný spínač, který určuje min. hladinu (pro vyčerpávání max. hladinu) a spustí proces doplňování (nebo vyčerpávání).
- Svorka PR: Nezapojeno

## První spuštění

1. Zapojte modul dle popisu výše
2. V menu **Automatizace** nastavte položku Automatizace na ZAP.
3. Spusťte doplňování aktivací spínače SW2 nebo v menu **Automatizace→Doplňování** zvolte Ruční doplň.

## Nastavení

Jednotka umožnuje nastavit parametry dle výpisu struktury menu níže. Pro samotné doplňování jsou důležité především tyto parametry:

- MaxDobaDopln: Určuje maximální dobu, po kterou je aktivován výstup M (tedy např. čerpadlo nebo ventil). Po uplynutí této doby se výstup deaktivuje. Parametr slouží především jako ochranná funkce, aby nádrž nepřetekla v případě, že se neaktivuje plovákový spínač a nevypne tedy proces doplňování. Tuto funkci je možno vypnout nastavením času na 00:00.
- Menu Koncové spínače: Obsahuje tři parametry: 
  - Parametr **Použít [Ano/Ne]** určuje, zda se bude vyhodnocovat stav spínačů/plováků SW1 a SW2. Je-li hodnota nastavena na **Ne**, pak je možné doplňování aktivovat pouze ručně v menu a doplňování se zastaví pouze po uplynutí doby MaxDobaDopln (pokud je doba 00:00, nevypne se výstup nikdy).
  - Parametr **Typ spínačů** určí, zda jsou použity spínače/plováky se spínacím (NO) kontaktem nebo rozpínacím (NC) kontaktem.
  - Parametr **Spín. základ.** určuje, který spínač je povážován za základní a určuje max. hladinu vody.

## Struktura menu

- Nastavení
  - Automatizace >>
    - Automatizace [Zap./Vyp.]
    - Doplňování
      - Ruční doplňování >> [Spustí doplňování ručně]
      - MaxDobaDopln [čas]
  - Datum a čas >>
    - Datum [01/01/1970]
    - Čas [12:00:00]
    - Formát času [12/24 hod.]
  - Obrazovka >>
    - Vypn. při nečin. [Zap./Vyp.]
    - Vypnout po [čas v min.]
  - Paměť >>
    - Uložit nastavení >> 
    - Obnovit výchozí >>
  - Koncové spínače
    - Použít [Ano/Ne]
    - Typ spínačů [NO (spínací kontakt), NC (rozpínací kontakt)]
    - Spín. základ [SW1/SW2] – Určí, zda max. hladinu indikuje spínač SW1 nebo SW2
- O Produktu
