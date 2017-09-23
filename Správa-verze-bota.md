Původní projekt spelunk bot může být vytvořený pro špatnou verzi překladače (Visual studia). Obsahuje totiž odkazy na systémové knihovny dll, které používá a které si vytváří Visual studio při instalaci. Bot je konkrétně nastaven pro knihovny v120, což by mělo být ohlášeno chybějícím souborem (např. MSVCP120D.dll) a chybovou hláškou při spuštění programu s botem.

Pro odstranění problému je potřeba buď stáhnou všechny chybějící knihovny a dodat je do správné složky v počítači. Nebo přenastavit projekty na nové verze souborů a oba používané projekty překompilovat do nové verze takto:

Nejdříve spustíme projekt Spelunkbots ve složce DLL Solution. Tento projekt otevřeme a vybereme Solution -> Properties -> Configuration Properties -> General, kde Platform Toolset nastavíme na aktuální verzi Visual Studia. Po té celý projekt znovu zkompilujeme.

Obdobně pak pokračujeme pro projekt Bot v DLL Solution.