Původní projekt spelunk bot může být vytvořený pro špatnou verzi překladače (Visual studia). Obsahuje totiž odkazy na systémové knihovny dll, které používá a které si vytváří Visual studio při instalaci. Bot je konkrétně nastaven pro knihovny v120, což by mělo být ohlášeno chybějícím souborem (např. MSVCP120D.dll) a chybovou hláškou při spuštění programu s botem.

// screen

Pro odstranění problému je potřeba buď stáhnou všechny chybějící knihovny a dodat je do správné složky v počítači (informace na internetu). Nebo přenastavit projekty do nové verze souborů a oba používané projekty překompilovat do nové verze takto:
