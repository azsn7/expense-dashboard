# Kiadási dashboard

Egyoldalas, böngészőben futó dashboard, amely egy cég kiadásait mutatja be: hova megy a pénz, és mi halad rossz irányba.

> **A közzétett oldalon szereplő számok mintaadatok.** Nem valódi vállalati kiadások.

## Mit mutat

- **Fő mutatók:** a teljes időszak kiadása, a változás az előző hónaphoz képest (a „Rossz irány” vagy a „Jó irány” felirattal) és a leggyorsabban növekvő kategória.
- **Havi trend:** a kiadások alakulása hónapról hónapra.
- **Kategóriák:** a teljes időszak kiadása kategóriánként, a legnagyobbtól a legkisebbig. Kiemelés jelzi, ha egy kategória az utolsó hónapban legalább 50%-kal többet költött, mint az előző 3 hónap átlagában.
- **Mennyire bízhatsz a számokban:** automatikus lista mindarról, ami pontatlanná teheti az eredményt, például elavult adat, részleges hónap, lehetséges duplikátum, hiányzó összeg vagy nyitott, kérdéses tétel.
- **Összes tétel:** szűrhető táblázat, kategória, hónap és „csak a megjelölt tételek” szerint.

A terrakotta szín mindig rossz irányt jelez.

## Hogyan készült

A dashboard a **[Claude Code](https://claude.com/claude-code)** irányításával készült. Egy ember adta meg a célt és a követelményeket, és ellenőrizte az eredményt, a kódot pedig a Claude írta. Az egész egyetlen önálló HTML-fájl (`index.html`), keretrendszer, build-lépés és külső függőség nélkül.

## Hogyan frissülnek az adatok

**A közzétett adat.** Az oldal által megjelenített adatkészlet közvetlenül az `index.html` fájlba van beágyazva, egy `<script type="text/csv" id="beepitett-adat">` blokkba. A frissítés lépései:

1. Cseréld le a blokk tartalmát az új CSV-re. A fájlnak a teljes időszakot kell tartalmaznia, nem csak az új hónapot.
2. Commitold és pushold a változást a GitHubra.
3. A Vercel a push után automatikusan újra közzéteszi az oldalt, és pár perc múlva már az új adat látszik.

A beágyazott adat oszlopai: `Date,Vendor,Category,Amount,Notes`. A dátum `ÉÉÉÉ-HH-NN` formában szerepel (például `2026-07-14`), az összeg pedig tizedesponttal, pénznemjel nélkül (például `149.90`).

**Saját adat megtekintése.** Bármelyik látogató ráhúzhat egy ugyanilyen formátumú CSV-fájlt az oldalra, vagy betöltheti a „CSV betöltése…” gombbal. A fájlt a böngésző helyben dolgozza fel. Nem töltődik fel sehova, és senki más nem látja. A böngésző megjegyzi a fájlt a következő látogatásig. A „Beépített adat visszaállítása” link visszahozza a közzétett adatot.

## Helyi futtatás

Nyisd meg az `index.html` fájlt bármely böngészőben. Nem kell hozzá szerver, telepítés vagy internetkapcsolat.
