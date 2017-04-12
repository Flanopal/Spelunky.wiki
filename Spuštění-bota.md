Základem aplikace vlastní inteligence pro agenta je připojení vlastního kódu do makeru, který ho následně spustí s dalším spuštěním samotné hry. Nejdříve je nutné správně nastavit skript, který bota nahraje. Možnost tohoto nastavení je v dříve zmíněné složce BOTSCRIPT, v souboru PlayerChoice.

//image

V tomto souboru je definována proměnná bot, která se používá pro rozhodování v následujícím switchi a vybere aplikovaného bota. Jak je také vidět, tak ve složce Scripts se nacházejí některé, ne příliš sofistikované, implementace. Možnost jejich volby je ve switchi zabudovaná. 
Pro vytvoření bota lze pak aplikovat 2 způsoby, prvním lze vytvořit bota přímo jako nový skript v Game makeru, obdobně jako jsou vytvořeny ty příkladové. Tento způsob je spíše vhodnější pro jednodušší verze využívající jen základní prvky a rozhraní, které program pro Boty nabízí. Obdobně ho lze pak vybrat dopsáním jeho varianty do tohoto switche.
Druhý způsob, vhodnější pro komplexnější návrhy je pak ten, že inteligenci implementujeme v C++ kódu v přiloženém projektu a do bot selektoru nahrajeme pomocí dynamicky linkované knihovny. V tomto případě v předchozím výběru dosadíme do proměnné bot hodnotu 1 a zavoláme tak BotDLLSelector, který podle celočíselného parametru zavolá příslušného bota implementovaného v dll souboru.

// link implementace vlastního bota