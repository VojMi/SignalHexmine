# Signál

Hexagonální hledač min s 91 políčky. Odkryté políčko neukazuje počet sousedních min, ale součet signálů všech min: mina přidává 3 svému políčku a první vrstvě, 2 druhé vrstvě a 1 třetí. Každá deska jde dohrát čistou logikou.

## Spuštění

Otevři dvojklikem `dist/index.html`. Nepotřebuje server ani internet.

## Ovládání

| Akce | Myš | Dotyk | Klávesy |
|---|---|---|---|
| Odkrýt | levé tlačítko | klepnutí | Enter |
| Vlajka | pravé tlačítko | podržení, nebo přepínač dole | F |
| Rychlé odkrytí | dvojklik na číslo | dvojité klepnutí | C |
| Výběr políčka | najetí | klepnutí na odkryté | šipky |
| Nápověda, zbytkový signál, zvuk, nová hra | tlačítka | tlačítka | H, R, M, N |

Rychlé odkrytí funguje, když vlajky do vzdálenosti 3 dávají přesně hodnotu čísla. Zbytkový signál ukazuje čísla po odečtení vlajek.

## Vývoj

Potřebuje Node.js 22 nebo novější. Hra, testy ani měření nemají žádné závislosti.

- `npm run build` složí hudbu a sestaví `dist/index.html`
- `npm test` spustí unit testy (před prvním spuštěním je potřeba build)
- `npm run difficulty` změří obtížnost do `reports/`
- `npm run check` spustí postupně build, testy a měření
- `npm run browser` po `npm install` odehraje hru v nainstalovaném Chromu nebo Edgi a uloží snímky do `reports/screenshots`

`src/core` je herní logika bez DOM a zvuku, `src/audio` přehrávání MIDI, `src/ui` rozhraní a `scripts/compose.mjs` skladba.

## Rozhodnutí

- Kolo úvahy sbírá všechny závěry dané úrovně najednou, teprve potom se odkrývá; naměřené hodnoty tak odpovídají referenci.
- Deska náročnější, než dovoluje strop úrovně, se nepoužije ani po 3 sekundách; náhradní je nejtěžší řešitelná deska do tohoto stropu.
- Když do 3 sekund není žádná řešitelná deska, hledá se dál, protože deska s hádáním se nesmí použít nikdy.
- Odkaz `#u=úroveň&s=seed&p=q,r&k=pokus` se před použitím ověří řešičem; odkaz na desku s hádáním se odmítne.
- Hry z odkazu a opakované desky se nepočítají do rekordů, protože hráč může znát řešení.
- U desky z odkazu běží čas až od první akce hráče.
- Rekord je nejkratší čas a ukládá se k němu počet kliků.
- Vlajky jdou pokládat až po prvním odkrytí, dřív miny neexistují.
- Do kliků se počítá každé odkrytí, položení i sebrání vlajky a rychlé odkrytí (dvojklik jako jedna akce).
- Nápověda nejdřív hlásí miny, které hráč ještě neoznačil, protože další závěry na nich stojí.
- Opakované zobrazení stejné nápovědy se počítá jednou.
- Úspěšnost botů se měří čtyřmi hrami na desku kvůli menšímu šumu.
- Zvuk sonaru zní při klepnutí na odkryté políčko, ne při každém pohybu myši.
- V režimu Kontrast se čas překresluje po 10 sekundách kvůli e-ink displejům.
- Výchozí vzhled se řídí nastavením systému (tmavý nebo světlý).
- Vlny záblesků při výbuchu a výhře kreslí canvas, protože desítky animovaných vrstev SVG sekaly obraz.
- Kontrola v prohlížeči používá `playwright-core` s už nainstalovaným prohlížečem, takže nic dalšího nestahuje.
