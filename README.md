# Násobič napětí z 9V baterie
Autor: Jirsa Tomáš

# Úvaha a cíl

**V tomto projektu chci ověřit teorii v simulátoru a postavit vlastní obvod a změřit jeho výstupní hodnoty**
Chtěl bych vytvořit zhruba 150V z 9V baterii. Pokud se mi povede toto splnit mohu přidat více a teoreticky 300V.
Mým cílem je se zlepšit v navrhování schémat, čtení schémat, zapojení podle schématu, práce se simulátorem a měření.

# Postup 
1. shlédnout video o teorii fungování obvodu na youtube
2. postavení obvodu v simulátoru falstad
3. navrhnout prototyp
4. vybrat součástky v elektroobchodu a nakoupit
5. obvod postavit dle schema
6. změřit hodnoty a tím ověřit teorii

# Součástky
22n/630V svitkový kondenzátor polypropylen

breadboard

1N5408 dioda uni 1000V/3A

NE555P časovač

2N7000 MOSFET N-FET 60V/0,35A TO92

1n/50V keramický kondenzátor

Rezistor 1K

Rezistor 470K


# Jak to funguje?
Oscilátor generuje obdélníkový signál s amplitudou přibližně 7,5 V. Signál musí být proměnný, jinak by kondenzátory nefungovaly. MOSFET zapojený jako invertor vytváří z tohoto signálu signál s opačnou amlitudou. Když je strana kondenzátoru u budiče v "nule", kondenzátor se nabije přes diodu z předchozího uzlu. Když budič přejde do "+9V", napětí uzlu se zvýší o 9V a náboj se přes další diodu předá do následujícího stupně. Diody fungují jako jednosměrné ventily a zabraňují zpětnému vybíjení. Každý stupeň tak zvýší napětí přibližně o asi 8V a výstupní napětí by teoreticky mělo být 147V +-15%.

Obrázek "schema_pozice_1" a "schema_pozice_2" ukazuje dvě polohy proudění proudu přes invertor (budič) a přímo z generátoru signálu. Jsou to screenshoty z simulátoru.



# Problém
1. **objednal jsem pomalé diody na vysokofrekvenční obvod**
   řešení je, že buď seženu rychlé diody/schottkyho nebo zmenším frekvenci z asi 25KHz na 1500Hz, aby dioda stíhala
   
2. Voltmetr má 10M ohm. Náš zdroj je velice, ale velice měkký a tedy při pouhém měření voltmetrem je výsledné napětí menší než naprázdno. Řešení je větší FREKVENCE asi 60Khz, s kterou lineárně roste tvrdost. Frekvenci mně blokuje bod 1.
   


# Měření



# Doplnění 

soubor "falstad_kod_schema.txt" lze importovat do programu [https://www.falstad.com/circuit/](https://www.falstad.com/circuit/) a zkusit tím teorii přiložil jsem i přímo odkaz na zapojení (nevím jestli bude fungovat dlouhodobě)




https://www.falstad.com/s.py?s=OewEMY
https://www.falstad.com/circuit/
https://www.youtube.com/watch?v=4alV5LzHLE4
https://www.hadex.cz/
