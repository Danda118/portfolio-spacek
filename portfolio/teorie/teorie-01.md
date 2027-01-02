# Teorie – Blok 1: střižná forma do lisu (Inventor)

## Co jsem se naučil

Za mě jsem se nejvíce naučil tvořit technické výkresy, ve kterých jsem dokázal správně okótovat strany, díry a samozřejmě také osy děr. Největší radost mi ale udělalo to, že jsem se naučil vyplňovat popisové pole.

---

## Jak funguje modelovaní v Inventoru

Modelování v programu Autodesk Inventor funguje na principu vytváření trojrozměrných (3D) modelů součástek. Nejprve se vytvoří základní tvar součástky, který se následně upravuje pomocí různých funkcí, jako je vytváření otvorů, zaoblování hran, zkosení nebo vytváření drážek. Program umožňuje modelovat jednoduché i složitější součástky podle přesných rozměrů. Velkou výhodou Inventoru je parametrické modelování, díky kterému lze kdykoliv změnit rozměry součástky, aniž by se musela vytvářet celá znovu. Z vytvořeného 3D modelu lze také vytvořit technický výkres, který obsahuje potřebné pohledy, řezy a rozměry pro výrobu součástky.


---

## Práce s technickými výkresy

V technickém výkresu musíme nejprve vložit potřebné pohledy na součástku, například přední, boční a horní pohled. Poté musíme součástku správně okótovat, tedy doplnit všechny důležité rozměry, jako jsou délky, šířky, výšky a průměry otvorů. Dále je potřeba doplnit osy a středové čáry, případně řezy a detaily, které zobrazují vnitřní části součástky. Do výkresu také vyplníme popisové pole




<img width="1586" height="1122" alt="image" src="https://github.com/user-attachments/assets/13365c3a-f9dd-4d4d-9225-830c4b1d2e81" />
- Zde ukazuji jeden z mých technických výkresů(základová deska), které jsem dělal toto pololetí.

---

## Popisové pole

Popisové pole je tabulka, která se nachází v pravém dolním rohu technického výkresu. Slouží k uvedení základních informací o zobrazované součástce. Najdeme v něm název součástky, jméno autora výkresu, datum vytvoření, použité měřítko, hmotnost, materiál a číslo výkresu. Tyto údaje pomáhají při orientaci ve výkresu a při následné výrobě součástky.

---

## Sestava modelu v Inventoru

Sestava modelu v programu Autodesk Inventor znamená propojení několika jednotlivých 3D součástek do jednoho celku, který představuje výsledný výrobek nebo zařízení. Při vytváření soustavy musíme jednotlivé součástky vložit do společného prostředí a správně nastavit jejich polohu a vzájemné spojení. Součástí práce je také kontrola, zda do sebe jednotlivé díly správně zapadají a zda se mohou požadovaným způsobem pohybovat. Sestava modelu nám umožňuje zobrazit, jak bude výsledný výrobek vypadat a jak budou jeho jednotlivé části spolupracovat.


<img width="1672" height="1006" alt="image" src="https://github.com/user-attachments/assets/586071b4-07d7-44bb-bd39-f75dcfd59886" /> - Ukázka sestavy z `block-01.md`

---

## Slovník pojmů

Pojmy, které jsem se naučil během tohoto bloku a vlastními slovy vysvětlím, co znamenají.

---

**Algoritmus**
Přesný postup řešení nějakého problému. Musí mít jasný začátek, konec a každý krok musí být jednoznačný. Například postup pro výpočet průměru: sečti čísla, vyděl počtem prvků.

---

**Funkce**
Pojmenovaný blok kódu, který dělá jednu konkrétní věc. Zavolám ji jménem a může mi vrátit výsledek přes `return`. Funkce jsem použil proto, abych stejný kód nemusel psát vícekrát.

---

**Parametr**
Vstup funkce – proměnná, kterou funkci předám při volání. Funkce `vypocitej_soucet(cisla)` má parametr `cisla`. Rozdíl oproti běžné proměnné je v tom, že parametr existuje jen uvnitř funkce.

---

**Návratová hodnota**
To, co funkce vrátí přes `return`. Nemusí to být číslo – může to být seznam, slovník nebo `None` (nic). Pokud funkce nemá `return`, vrací automaticky `None`.

---

**List (seznam)**
Datová struktura pro ukládání více hodnot za sebou. Píše se do hranatých závorek: `[1, 2, 3]`. Prvky mohou být různého typu. Přistupuji k nim přes index začínající od nuly: `seznam[0]` je první prvek.

---

**Dictionary (slovník)**
Datová struktura ukládající páry klíč–hodnota. Píše se do složených závorek: `{"jmeno": "Kamil", "vek": 17}`. Na rozdíl od listu nepřistupuji přes číselný index, ale přes klíč: `zaznam["jmeno"]`.

---

**Výjimka (Exception)**
Chyba, která nastane za běhu programu – například dělení nulou nebo zadání textu místo čísla. Pokud ji nezachytím, program spadne s chybovou hláškou. Zachytávám ji přes `try/except`.

---

**Modul**
Soubor s Pythonem kódem (`.py`), který obsahuje funkce nebo proměnné určené pro použití jinde. Importuji ho přes `import nazev_modulu`. Výhoda je, že logicky oddělím části programu do samostatných souborů.

---

**Git**
Nástroj pro verzování kódu – sleduje historii změn v souborech. Každá uložená verze se nazývá commit. Díky Gitu jsem se mohl vrátit k předchozí funkční verzi, když jsem něco pokazil.

---

**Commit**
Jeden „snímek" stavu projektu uložený v Gitu. Každý commit má zprávu popisující, co se změnilo. Správná zpráva říká co a proč, ne jen „oprava" nebo „update".

---

**GitHub**
Webová platforma pro ukládání a sdílení Git repozitářů. Umožňuje přistupovat ke kódu odkudkoli a sdílet ho s ostatními.

---

## Zdroje

- [https://docs.python.org/3/tutorial/errors.html](https://docs.python.org/3/tutorial/errors.html) – výjimky v Pythonu
- [https://docs.python.org/3/tutorial/inputoutput.html](https://docs.python.org/3/tutorial/inputoutput.html) – práce se soubory
- [https://git-scm.com/doc](https://git-scm.com/doc) – Git dokumentace
