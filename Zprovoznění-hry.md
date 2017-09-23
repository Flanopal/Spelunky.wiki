Pro spuštění hry, ať už ve verzi s botem, nebo originální stačí pak v Game makeru kliknout na zelenou šipku v levém horním rohu (popisek Run the game).
Při přímém spuštění verze s botem je však možné, že z okna vyskočí chybová hláška.

"ERROR in
action number 1
of Create Event
for object OScreen: .... "

Tato hláška je způsobená nenastavením datových parametrů při vytváření vstupního Levelu. Abychom tento problém opravili, musím projít příslušné skripty, které Game maker spouští při startu aplikace a chybu opravit v nich.
Většina skriptů, které jsou práci s botem důležité, se nachází v levém rozbalovacím menu Game makeru ve složce s příhodným názvem Scripts. V této složce dále pokračujeme do složky AI Toolset. Je zde několik další složek obsahující skripty, se kterými je možné si pohrát, nás však budou nejvíce zajímat složky BOTSCRIPTS, a nyní složka GLOBAL. V ní tedy otevřeme soubor LevelParameters. V tomto souboru pak okomentujte řádky s komentáři // marathon seed 1 a // maraton seed 2.
Zbylé dva řádky necháme zakomentované, jejich okomentováním bychom přepsali seed programu, podle kterého načítá jednotlivé úrovně a program by vyhazoval při načítání jednotlivých levelů další chybovou hlášku.

[Spuštění bota](https://github.com/Flanopal/Spelunky/wiki/Spu%C5%A1t%C4%9Bn%C3%AD-bota)