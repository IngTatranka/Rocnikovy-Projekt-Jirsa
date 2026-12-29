# Násobič napětí z 9V baterie
Autor: Jirsa Tomáš

# Úvaha a cíl

**V tomto projektu chci ověřit teorii v simulátoru a postavit vlastní obvod a změřit jeho výstupní hodnoty**
Chtěl bych vytvořit zhruba 60V na 6. stupni (a dodatečně jako experiment na 12. až 13. stupni 100V) z 9V baterie pomocí obvodu zvaného Cockcroft-Waltonův násobič s invertorem.
Cílem je se zlepšit v navrhování schémat, čtení schémat, zapojení podle schématu, práce se simulátorem a měření.

**SCHÉMATA JSOU JEN DO 6. STUPNĚ, PROTOŽE HLAVNÍ CÍL JE DEMONSTROVAT FUNKCI NÁSOBIČE NA 6. STUPNI. 13. STUPEŇ JE JEN ZAJÍMAVOST A NENÍ URČEN K PODKLADU PRO HODNOCENÍ TEDY NEJSOU ZNÁZORNĚNY NA SCHÉMATECH.**


# Postup 
1. shlédnout video o teorii fungování obvodu na youtube
2. postavení obvodu v simulátoru falstad
3. navrhnout prototyp
4. vybrat součástky v elektroobchodu a nakoupit
5. obvod postavit dle schema
6. změřit hodnoty a tím ověřit teorii

# Součástky

- 22n/630V svitkový kondenzátor polypropylen
- breadboard
- 1N5408 dioda uni 1000V/3A
- NE555P časovač
- 2N7000 MOSFET N-FET 60V/0,35A TO92
- 1n/50V keramický kondenzátor
- Rezistor 1K
- Rezistor 470K
- Multimetr ve funkci voltmetru
  
# Schéma

![Schéma_papír](SCHÉMATA/Schéma_papír.png)

# Jak to funguje?
Oscilátor generuje obdélníkový signál s amplitudou přibližně 7,5 V. Signál musí být proměnný, jinak by kondenzátory nefungovaly. MOSFET zapojený jako invertor vytváří z tohoto signálu signál s opačnou amlitudou. Když je strana kondenzátoru u budiče v "nule", kondenzátor se nabije přes diodu z předchozího uzlu. Když budič přejde do "+9V", napětí uzlu se zvýší o 9V a náboj se přes další diodu předá do následujícího stupně. Diody fungují jako jednosměrné ventily a zabraňují zpětnému vybíjení. Každý stupeň tak zvýší napětí přibližně o asi 8V a výstupní napětí by teoreticky mělo být 50V-60V.

Obrázek "schema_pozice_1" a "schema_pozice_2" ukazuje dvě polohy proudění proudu přes invertor (budič) a přímo z generátoru signálu. Jsou to screenshoty ze simulátoru.

![Schéma pozice 1](SCHÉMATA/Schéma_pozice_1.png)
![Schéma pozice 2](SCHÉMATA/Schéma_pozice_2.png)

# Problém
1. **objednal jsem pomalé diody na vysokofrekvenční obvod**
 - řešení je, že buď seženu rychlé diody/schottkyho nebo zmenším frekvenci z asi 25KHz na 1500Hz, aby dioda stíhala vypínat a zapínat.
   
   
3. Voltmetr má 10M ohm. Náš zdroj je velice, ale velice měkký a tedy při pouhém měření voltmetrem je výsledné napětí menší než naprázdno.
- Řešení je větší FREKVENCE asi 60Khz, s kterou lineárně roste tvrdost. Frekvenci mně blokuje problém 1.
   

# Měření a závěr

Změřím v praxi zapojení. Obvod nechám běžet několik sekund a poté voltmetrem změřím výstupní napětí na 6. stupni a na 13..

Zjistil jsem, že na konci diody na 6. stupni je 51V a na 13. stupni 100,9V což by zhruba odpovídalo počítaným ztrátam a přitom každá jeden kondenzátor obvodu přidá zhruba 7-8V viz graf.

- na 13. stupni je 100,9V
- na 11. stupni je 87V
- na 9. stupni je 72,8V
- na 7. stupni je 58,5V
- na 6. stupni je 51V
- na 5. stupni je 43,5V
- na 4. stupni je 36V
- na 3. stupni je 28,2V
- na 2. stupni je 20,2V
- na 1. stupni je 12,2V
- na 0. stupni je 8,5V

![Graf porovnání](GRAF_porovnání.png)
![13_101V](13_101V.jpeg)
![Zapojení přídavek](Zapojení%2Bpřídavek.jpeg)

**Mezi 0. a 1. není ale skok 8V podle předpokladu. Je tam 12,2V v realitě, ale v simulátoru 17,7V. Simulátor nepočítal s nepřímo úměrným zvětšování hodnoty napětí.**


# Doplnění 

soubor „falstad_kod_schema.txt" lze importovat do programu [https://www.falstad.com/circuit/](https://www.falstad.com/circuit/) a zkusit tím teorii přiložil jsem i přímo odkaz na zapojení (nevím jestli bude fungovat dlouhodobě)
- odkaz na simulátor: [https://www.falstad.com/s.py?s=oofTxT](https://www.falstad.com/s.py?s=oofTxT)


v složce „MĚŘENÍ" jsou fotky z měření každého stupně po 7. a poté 9.;11.;13.
- fotky se jmenují X_Y přičemž X je kolikátý je to stupeň a Y je naměřená hodnota ve V. Je to pro kontrolu a utvoření grafu.

Fotky schémat se nacházejí ve složce „SCHÉMATA"

**Doporučuji si projít všechny přiložené soubory**


# Úpravy 

**Changelog 1.1 29.12.2026**

- zvětšení stupně násobení z 6 na 13 a měřil napění na 13. stupní jako maximální (100,9V). Pro projekt je to pouze pro lepší pochopení, stále je hlavní cíl měření a demonstrace na 6. stupni.
- nový měřící přístroj ve funkci voltmetru
- graf postupného zvětšování napětí na závislosti na stupních
- veliké zlepšení přehlednosti nahraných fotek a souborů
- znovunafocení fotek pro aktuálnější zapojení
- menší úpravy README podle nových hodnot
- veliké zlepšení README formátování
- doplnění popisků a vysvětlivek pro přehlednost
- doplnění závěru


# Citace

[1]FALSTAD, Paul. Circuit Simulator Applet. Online. [cit. 2026-12-15]. Dostupné z: [https://www.falstad.com/circuit/](https://www.falstad.com/circuit/)

[2]Let's build a voltage multiplier!. YouTube. Online. Autor: Ben Eater. 4. 2. 2023. [cit. 2026-12-15]. Dostupné z: [https://www.youtube.com/watch?v=4alV5LzHLE4](https://www.youtube.com/watch?v=4alV5LzHLE4)

[3]HADEX: elektronické součástky. Online. [cit. 2026-12-15]. Dostupné z: [https://www.hadex.cz/](https://www.hadex.cz/)

[4]ANTHROPIC. Claude San Francisco: Anthropic, 2026 [cit. 2026-12-15]. Použito pro tvorbu a kontrolu schémat. Dostupné z: [https://claude.ai/](https://claude.ai/)

[5]GOOGLE. Gemini. [cit. 2026-12-15]. Použito pro pomocné výpočty a graf. Dostupné z: [https://gemini.google.com/](https://gemini.google.com/)

[6]GITHUB, INC. GitHub. Online. © 2026. [cit. 2026-12-15] Dostupné z: [https://github.com/](https://github.com/).
