Základem fungování bota je pomocný program GameMaker.
Ten a další pomocné soubory a knihovny jsou zde:
[GameMaker](https://github.com/GET-TUDA-CHOPPA/SpelunkBots)

Po stažení souboru SpelunkBots-master rozbalte cílový archiv, obsahující složky:
DLL Solution – obsahuje samotné zdrojové C++ kódy pro podporu vytváření uživatelských botů
Game_Maker8 – obsahuje program Game maker, který umožní spouštět uživatelské boty v instanci hry.
Source – obsahuje samotnou hru Spelunky, kterou je možné si spustit a zahrát pro představu o světě a možnostech agenta.

Game Maker

Tento program je základem spuštění námi vytvořených botů. Pro inicializaci naším konkrétním botem je nutné nejprve nahrát příslušný soubor, který otevře rozhraní pro spouštění botů.
Tento soubor má typicky příponu .gmk
Inicializační soubor nahrajeme pomocí rozbalovacího menu File v levém horním rohu a položky Open. Dále v průzkumníku vybereme složkou Source a její vnitřní složku obsahující hru Spelunky. Zde jsou 2 .gmk soubory.

spelunkbots.gmk – tento soubor nahraje rozhraní pro spouštění botů ve hře
Spelunky.gmk – tento soubor nahraje do Game makeru samotnou hru Spelunky, část jejího obsahu, který Game maker zobrazí je až na pár výjimek shodný s obsahem spelunkbots.gmk

[Zprovoznění hry](https://github.com/Flanopal/Spelunky/wiki/Zprovozn%C4%9Bn%C3%AD-hry)