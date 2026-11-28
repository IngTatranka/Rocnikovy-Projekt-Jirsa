# Násobič napětí z 9V baterie
Autor: Jirsa Tomáš

# Úvaha a cíl

**V tomto projektu chci ověřit teorii v simulátoru a postavit vlastní obvod a změřit jeho výstupní hodnoty**
Chtěl bych vytvořit zhruba 150V z 9V baterii. Pokud se mi povede toto splnit mohu přidat více a teoreticky 300V.


# Postup 
1. shlédnout video o teorii fungování obvodu na youtube
2. postavení obvodu v simulátoru falstad
3. navrhnout prototyp
4. vybrat součástky v elektroobchodu a nakoupit
5. obvod postavit dle schema
6. změřit hodnoty a tím ověřit teorii

# Součástky
22n/630V svitkový kondenzátor polypropylen
Univerzální DPS deska RM=2,54mm 18x30cm vrtaná
1N5408 dioda uni 1000V/3A
NE555P časovač
DIP8 patice obyčejná
2N7000 MOSFET N-FET 60V/0,35A TO92
1n/50V keramický kondenzátor
Rezistor 1K
Rezistor 470K
rezistor 1M

# Jak to funguje?




# Problém
1. **objednal jsem pomalé diody na vysokofrekvenční obvod**
   řešení je, že buď seženu rychlé diody/schottkyho nebo zmenším frekvenci z asi 25KHz na 1500Hz, aby dioda stíhala
   
2. Voltmetr má 10M ohm. Náš zdroj je velice ale velice měkký a tedy při pouhém měření voltmetrem je výsledné napětí menší než na prázdno. Řešení je větší FREKVENCE 60Khz, s kterou lineárně roste tvrdost. Frekvenci mně blokuje bod 1.
   

cíl/zadání, postup řešení/myšlenkovou mapu/diagramy/bloková schémata, schéma zapojení, tabulky, grafy, fotografie/printscreeny



https://www.falstad.com/circuit/
https://www.youtube.com/watch?v=4alV5LzHLE4
https://www.hadex.cz/
