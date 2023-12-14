**JavaDoc**<br/>
- Vygenerovaná JavaDoc je v repozitáři ve složce JavaDoc 

**Základní technologie**<br/>
- Java: JDK 17 LTS
- Maven
- Prostředí: IntelliJ IDEA
- MVC architektura

**Knihovny**<br/>
- GUI knihovna Swing
- Abstract Window Toolkit
- Java.util

**Základní třídy**
- GamePanel: Nastavení obrazovky a spuštění vlákna a listeneru<br/>
- KeyHandler: Zachytávaní událostí na klávesnici<br/>
- Main: Spouštěč<br/>
- Person: Instance hráče, který se pravidelně přepočítává a vykresluje<br/>
- Enemy: Jednotlivé instance nepřátel.<br/>
- Weapons: Manager pro zbraně, update, defaultní hodnoty a výkres<br/>
- TileManager: Zpracování a následné vykreslení mapy<br/>

 
**STRUKTURA MAPY:** Textový soubor s kódovanou strukturou je nahrán z resources a konvertován v metodě _loadMap_ do dvourozměrného pole.<br/>
![Snímek_obrazovky_2023-04-14_v_17.54.41](uploads/b9f405643c9ffee5e860e06e91a8dbb5/Snímek_obrazovky_2023-04-14_v_17.54.41.png)
<br/>
Každý kód v textovém souboru má konkrétně přiřazen obrázek. To je implementováno v metodě _SetTileImage_, kde se do pole tile na konkrétní indexy nahraje daný obrázek z resources. _TileManager_ pomocí volání těchto metod zajistí, aby se na obrazovce zobrazily správné obrázkové dlaždice podle kódování v textovém souboru. Velikost obrazovky je definována v _GamePanelu_. Pokud má textový soubor více řádků nebo sloupců, než je požadovaný rozměr, tak jsou přebývající hodnoty ignorovány a nevykresleny.<br/>

**ENTITY:** _GamePanel_ má své entity, které mají své parametry. Entity se dělí na dva typy: hráč, kterého ovládá uživatel, a nepřítel.<br/> 
Pohyb: Hráč i nepřítel se pohybuje o předem určenou velikost pixelů daným směrem. Tento pohyb není závislý na dlaždicích podle kterých se vykresluje mapa. Podle směru pohybu je přiřazena sekvence obrázků (řízení metodou _getPlayerImage_).<br/> 
Hráčův pohyb je indikován na základě událostí v _KeyHandleru_ a nemůže přesáhnout hranice “obrazovky” definované v _GamePanelu_. <br/>
Nepřítelův pohyb je řízen na základě pohybu hráče. Pokud se hráč k nepříteli přiblíží na jednu konkrétní vzdálenost (vypočteno v metodě _calculateHypotenuse_ pomocí Pythagorovy věty, kam se dosadí souřadnice hráče), tak se nepřítel začne hýbat a díky cyklickému volání metody _calculateHypotenuse_ a _moveShortestPath_ je hráč nepřítelem sledován do té doby, než ho zabije.Velikost obrázku entity je roven velikosti jedné dlaždice.<br/>

**SOUBOJ:** Při přiblížení nepřítele s hráčem dojde k souboji. Hráč může útočit různým stylem, podle toho, jakou má aktuální zbraň. Sečná zbraň má nejmenší omezení na počet úderů za čas. Střelná zbraň je v útoku pomalejší (šíp je možné vystřelit pouze v případě, že jiný šíp aktuálně neletí), než sečná a zbraň pastí je časově omezená (timer se spustí po vypuštění poslední pasti [paralelně s ostatními událostmi] a do uplynutí konkrétního času je nemožné ji použít [tzn. tlačítko **K** je neaktivní]. Útok je proveden podle směru natočení (tzn. podle poslední použité hodnoty _direction_). Stejným způsobem je veden útok nepřítele, ten v určitou sekvenci zaútočí směrem poslední hodnoty direction a z metody _checkPlayerPosition_ vrátí boolean hodnotu, zda došlo k zásahu hráče, či ne. Stejnou funkci, s hodnotami pozice nepřítele, využívá při útoku hráč.<br/>

**ZBRANĚ:** Hlavním "kontrolorem" při jakékoliv akci se zbrani je třída _Weapons_, které obsahuje veškerou komunikaci s JSON souborem, kde je zapsána aktuální zbraň. Provolávání kalkulace souřadnic u jednotlivých zbraní a volání vykreslení zbraně ve třídě _drawWeapons_. Při vykreslení je nutné zjistit aktuální zbraň a podle té se nejdříve zavolá jednotlivá třída z **Modelu**, která vypočítá souřadnice zbraně. Po zavolání je zbraň vykreslena. V jednotlivých třídách podle zbraně jsou také metody pro výpočet kolize zbraně s nepřítelem.<br/>

**INFOBAR A INVENTORY:** Díky funkcionalitě _extended_ na _Player_, _InfoBar_ a _Inventory_ aktualizovat na základě konkrétních událostí. _InfoBar_ je aktualizován při každém závolání metody _update_ ve třídě _Player_ pro kontrolu aktuálního stavu srdíček a případnou aktualizaci. _Inventory_ je spouštěn externě z _GamePanel_ třídy a reaguje skrze třídu _Player_ s třídou _Weapons_<br/>

**LOGGER:** Logger je zapisován do externího .log souboru s názvem _game.log_. Do tohoto souboru jsou zapisovány následující akce: Vytvoření nového hráče, stisknutí tlačítka **K**, smrt nepřítele a popřípadě smrt alfa samce. Logger slouží, při případné chybě, k zpětnému dohledání základních akcí. Inicializace loggeru probíhá ve třídě **GamePanel**.<br/>

**LOADER**: Na začátku hry je možné, stisknutím tlačítka **load game**, se připojit k poslednímu nesplněnému levelu. Loader je zapisován v externím .json souboru pod klíčem _level_ a int hodnotou posledního nesplněného levelu. Obsluha loaderu je zajištěna ve třídě **Loader** v  **Kontroleru**. Skrz tuto třídu lze měnit hodnotu levelu na konkrétní číslo, anulovat hodnotu zpět na začátek hry a vracet aktuální level.

**ZÁKLADNÍ STAVY APLIKACE:**
- Úvodní obrazovka s nastavením
- Start hry:<br/>
(cyklicky se opakující sekvence po každém levelu)<br/>
- Spawn hráče a nepřátel
- Pohyb a boj
- Zabití všech nepřátel*
- Spawn alfa samce
- Pohyb a boj
- Zabití alfa samce*
* pokud hráč umře, tak je stav informační obrazovky s oznámením smrti<br/>
(konec cyklu = dohrány všechny levely)<br/>
- Informační obrazovka s odkazem na úvodní<br/>