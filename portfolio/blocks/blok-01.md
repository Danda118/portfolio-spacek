# Blok 1 – střižná forma do lisu (Inventor)https://github.com/Danda118/portfolio-spacek/settings

## Cíl

Vytvořit střižnou formu do lisu, udělat její 3D model a sestavu v `Autodesk Inventoru`, zpracovat technický výkres a vytvořit její reálnou napodobeninu ve 3D tiskárně.
---

## Postup

Nejprve jsem si v rámci strojírenství vyhledal vhodný projekt. Při jeho výběru mi pomohl jeden ze zaměstnanců firmy, který mi následně poskytoval podporu a pomáhal mi vždy, když jsem si nevěděl rady.

Na projektu jsem začal pracovat modelováním v programu Autodesk Inventor. Následně jsem vyhledal potřebné výpočty pro stanovení střižné síly. K vytvořeným modelům jsem poté zpracoval technické výkresy, jejichž náročnost jsem bohužel podcenil, a zpětně si uvědomuji, že jsem na ně měl vyhradit více hodin, ale naštěstí s 3D modelem už jsem takovou práci jsem neměl.

Po dokončení náročných technických výkresů a 3D modelu jsem vytvořil sestavu celé střižné formy. Veškerou svou práci jsem následně zaznamenal na platformě `GitHub`, kde jsem popsal jednotlivé kroky projektu a zapsal si nové odborné pojmy, se kterými jsem se během práce setkal.

Na závěr projektu jsem si připravil prezentaci v délce  minut, ve které jsem představil nejen samotný projekt, ale také celý průběh jeho zpracování a svou cestu během jeho realizace.

Průběžně jsem vázal na `GitHub` s popisnými zprávami, abych se mohl vrátit k předchozí verzi, když jsem něco pokazil.

---

## Výstupy

- Soubory `main.py` a `uloziste.py` na GitHubu
- Data se ukládají do `data/zaznamy.txt`
- Ukázka výstupu střižné formy:

```
=== Sledování pitného režimu ===
1) Přidat záznam
2) Zobrazit historii
3) Konec

Volba: 1
Počet sklenic: 3
Uloženo. Celkem dnes: 3 sklenice (0.75 l)

Volba: 2
--- Historie ---
14:32  3 sklenice
15:48  2 sklenice
Celkem: 5 sklenic (1.25 l) — doporučeno: 8 sklenic (2 l)
```

---

## Reflexe

Aplikace funguje tak, jak jsem plánoval. Překvapilo mě, jak moc práce je jen ošetření špatných vstupů – myslel jsem, že to bude triviální, ale uživatel může zadat cokoli. Příště bych rovnou psal funkce kratší a více oddělené, protože funkce `zobraz_historii()` mi nakonec dělala víc věcí najednou a bylo těžší ji ladit. Verzování přes Git mi skutečně pomohlo – jednou jsem se vrátil o dva commity zpět, protože jsem rozbil načítání souboru.

---

## Teoretické pozadí (stručně)

V projektu jsem pracoval s funkcemi, výjimkami (`try/except`) a se soubory. Datové struktury jsem použil hlavně seznam (list) pro historii záznamů a slovník (dict) pro jeden záznam s časem a hodnotou. Kód je rozdělený do dvou modulů – `main.py` řídí tok programu, `uloziste.py` se stará o čtení a zápis dat. Verzování jsem dělal přes Git a repozitář je na GitHubu.

Podrobnější vysvětlení pojmů je v souboru `teorie.md`.

---

## Zdroje

- [https://docs.python.org/3/](https://docs.python.org/3/) – dokumentace Pythonu, hlavně sekce o souborech a výjimkách
- [https://realpython.com/python-exceptions/](https://realpython.com/python-exceptions/) – článek o ošetření výjimek, pomohl mi pochopit rozdíl mezi `except Exception` a konkrétními typy
- Ukázky z hodin – vzor pro strukturu modulu s funkcemi
