# Násobič napětí z 9V baterie
Autor: Jirsa Tomáš

# Úvaha a cíl

**V tomto projektu chci ověřit teorii v simulátoru a postavit vlastní obvod a změřit jeho výstupní hodnoty**
Chtěl bych vytvořit zhruba 60V z 9V baterie pomocí obvodu zvaného Cockcroft-Waltonův násobič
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

Multimetr ve funkci voltmetru

# Jak to funguje?
Oscilátor generuje obdélníkový signál s amplitudou přibližně 7,5 V. Signál musí být proměnný, jinak by kondenzátory nefungovaly. MOSFET zapojený jako invertor vytváří z tohoto signálu signál s opačnou amlitudou. Když je strana kondenzátoru u budiče v "nule", kondenzátor se nabije přes diodu z předchozího uzlu. Když budič přejde do "+9V", napětí uzlu se zvýší o 9V a náboj se přes další diodu předá do následujícího stupně. Diody fungují jako jednosměrné ventily a zabraňují zpětnému vybíjení. Každý stupeň tak zvýší napětí přibližně o asi 8V a výstupní napětí by teoreticky mělo být 50V-60V.

Obrázek "schema_pozice_1" a "schema_pozice_2" ukazuje dvě polohy proudění proudu přes invertor (budič) a přímo z generátoru signálu. Jsou to screenshoty ze simulátoru.


# Problém
1. **objednal jsem pomalé diody na vysokofrekvenční obvod**
   řešení je, že buď seženu rychlé diody/schottkyho nebo zmenším frekvenci z asi 25KHz na 1500Hz, aby dioda stíhala vypínat a zapínat.
   
2. Voltmetr má 10M ohm. Náš zdroj je velice, ale velice měkký a tedy při pouhém měření voltmetrem je výsledné napětí menší než naprázdno. Řešení je větší FREKVENCE asi 60Khz, s kterou lineárně roste tvrdost. Frekvenci mně blokuje problém 1.
   

# Měření a závěr

Změřím v praxi zapojení. Obvod nechám běžet několik sekund a poté voltmetrem změřím výstupní napětí.

Zjistil jsem, že na konci diody je 52,4V což by zhruba odpovídalo počítaným ztrátam a přitom každá jeden kondenzátor obvodu přidá zhruba 8V.


# Doplnění 

soubor "falstad_kod_schema.txt" lze importovat do programu [https://www.falstad.com/circuit/](https://www.falstad.com/circuit/) a zkusit tím teorii přiložil jsem i přímo odkaz na zapojení (nevím jestli bude fungovat dlouhodobě)

odkaz na simulátor: [https://www.falstad.com/s.py?s=oofTxT](https://www.falstad.com/s.py?s=oofTxT)


# Citace

[1]FALSTAD, Paul. Circuit Simulator Applet. Online. [cit. 2026-12-15]. Dostupné z: [https://www.falstad.com/circuit/](https://www.falstad.com/circuit/)

[2]Let's build a voltage multiplier!. YouTube. Online. Autor: Ben Eater. 4. 2. 2023. [cit. 2026-12-15]. Dostupné z: [https://www.youtube.com/watch?v=4alV5LzHLE4](https://www.youtube.com/watch?v=4alV5LzHLE4)

[3]HADEX: elektronické součástky. Online. [cit. 2026-12-15]. Dostupné z: [https://www.hadex.cz/](https://www.hadex.cz/)

[4]ANTHROPIC. Claude San Francisco: Anthropic, 2026 [cit. 2026-12-15]. Použito pro tvorbu a kontrolu schémat. Dostupné z: [https://claude.ai/](https://claude.ai/)

[5]GOOGLE. Gemini. [cit. 2026-12-15]. Použito pro pomocné výpočty. Dostupné z: [https://gemini.google.com/](https://gemini.google.com/)

[6]GITHUB, INC. GitHub. Online. © 2026. [cit. 2026-12-15] Dostupné z: [https://github.com/](https://github.com/).
