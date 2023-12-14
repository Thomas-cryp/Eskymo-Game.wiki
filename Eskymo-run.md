Semestrální projekt do předmětu PJV. ![Item](uploads/032421cafcda47390a25b3586e812b30/Item.png)<br/>
Autor: Tomáš Jelšík [(@jelsitom)](https://gitlab.fel.cvut.cz/jelsitom).<br/>



# Zadání
Vytvořte herní engine pro RPG hru, arkádu apod. V této hře bude hráč ovládat hrdinu, který bude procházet jednotlivé levely, v nichž bude sbírat předměty a bojovat s příšerami.

Typická RPG hra, která je tímto tématem zamýšlena je například tato https://darkwalllke.itch.io/simple-rpg

Nezapomínejte, že vaším cílem není vytvořit hru jako takovou (hodně levelů, příběh atd.), ale engine na spuštění a odehrání levelů popsaných externími soubory.
Hra bude umět načítat seznam předmětů ze souboru. Tyto předměty bude mít hráč na začátku hry. Na konci hry bude umět hra uložit seznam předmětů ve stejném formátu.
Každý level bude popsaný v externím souboru v rozumném formátu – je na vás jaký formát si zvolíte. Pro demonstraci stačí vytvořet jeden až dva levely hry na kterých bude předvedena funkčnost všech prvků, inventáře a boje s nepřítelem.
Pokud soubory s levely nejsou human-readable, musí být vytvořen editor těchto souborů.
V rámci hry bude implementován způsob souboje s příšerami.
Hrdina bude umět pomocí sebraných předmětů interagovat s dalšími předměty (otevře dveře klíčem, rozbije truhlu palicí atd.).
Herní engine musí být vybaven GUI.


# [Podmínky pro vypracování SP](https://cw.fel.cvut.cz/wiki/courses/b0b36pjv/semestral/start#podminky_pro_vypracovani_sp)

1. Pracuje se ve dvojicích nebo jednotlivě. Členové týmu nemusí být ze stejného cvičení.
2. Práce je vyvíjena za pomoci verzovacího systému GIT. Veškeré změny jsou ukládány výhradně na [http://gitlab.fel.cvut.cz](http://gitlab.fel.cvut.cz "http://gitlab.fel.cvut.cz"). Zadání pište do wiki u Vašeho projektu.
3. Na Gitlabu bude ve wiki do předepsaného termínu (14. 4. 2023) zapsáno téma práce a jména obou účastníků projektu.
4. Oba členové týmu se v předepsaný týden musí společně zúčastnit **kontrolního pohovoru** nad vypracovaným objektovým návrhem práce.
   * **Ideální stav práce připravené k této konzultaci je:**
     * Pokud bude použita komunikace po síti, doporučuje se specifikovat komunikační protokol - tedy jaká data a v jakém formátu se budou mezi serverem a klientem posílat. Tento protokol je zásadní a proto by se v průběhu další práce už ideálně neměl měnit
     * Student předvádí objektový návrh ideálně ve formátu kostry programu v Javě (balíčky, .java soubory). Ten by měl obsahovat definované třídy včetně vztahu dědičnosti mezi nimi, atributy tříd, hlavní metody všech tříd, pomocí kterých mezi sebou budou objekty komunikovat a také metody, které budou sloužit k ovládání objektů z <abbr title="Graphical User Interface">GUI</abbr>. Metody nemusí obsahovat tělo, ale je doporučeno, aby byl už připraven stručný Javadoc, který obsahuje textovou informaci, k čemu daná metoda nebo objekt slouží.
     * Objekty nemusí obsahovat privátní a jiné pomocné metody, stejně tak se nepředpokládá, že v metodách bude již definováno tělo.
     * Je možné konzultovat i materiál v jiné formě, ale musí z něj být patrné všechny informace, které jsou uvedeny výše.
5. Oba členové týmu se musí společně zúčastnit **odevzdání práce** na konci semestru (**26. 5. 2023**). Oba musí rozumět a být schopni odpovědět na otázky ohledně všech částí kódu (tedy ne jen svých).

## Technické požadavky na semestrální práci:

 1. Bude dokladovatelný postup projektu na GitLabu. Průběžně (každou hotovou funkcionalitu s popisem) komitují všichni členové týmu.
 2. Projekt bude v Mavenu.
 3. Oba účastníci projektu musí podílet na tvorbě <abbr title="Graphical User Interface">GUI</abbr>. Alespoň jedno netriviální okno bude vytvořeno bez požití Designeru v Netbeans nebo jiném “klikacím” nástroji.
 4. V projektu student předvede schopnost správně použít vlákna (za to se nepovažuje použití např. třídy Timer). Například vytvořením hodin reálného času, které interagují s průběhem hry.
 5. Několik netriviálních tříd bude pokryto unittesty nebo komplexnějším funkčním testem. Bude použit libovolný testovací framework.
 6. Budou použity loggery. Logovací zprávy bude možno zapnout nebo vypnout parametrem při spuštění
 7. Javadoc - Veškeré veřejné (public) prvky v programu musí mít smysluplný Javadoc.
 8. Kód bude vhodně okomentován.
 9. Návod/Popis - Na wiki FEL GitLabu musí být návod na používání programu (uživatelský manuál) a popis programu - jeho vlastností, struktura projektu, použité technologie (technická dokumentace). Pozor, nesuplujte Javadoc.
10. Angličtina - všechno kromě dokumentace na GitLabu musí být v angličtině. Anglicky musí být i Javadoc.


Zdroj: https://www.youtube.com/@RyiSnow