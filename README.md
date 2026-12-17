# Projekt Genealogiczny: Ród Stępińskich i Podleśnych z Lubartowa (1725–2026)

Kompletne repozytorium genealogiczne dokumentujące **10 pokoleń przodków** (od połowy XVIII wieku, jeszcze sprzed rozbiorów Polski!) z rodów **Stępińskich, Podleśnych, Kosiarskich, Wiącków, Zienkiewiczów, Pytysiów, Danielkiewiczów, Dziedziców i Romańskich** z Lubartowa, Zagród Lubartowskich, Łuckiej oraz Lisowa.

---

## 🏆 Najważniejsze ustalenia projektu

* **10 udokumentowanych pokoleń** (ponad **270 lat historii rodziny** w parafii św. Anny w Lubartowie!).
* **Protoplasta lubartowskich Stępińskich:** **Walenty Stępiński** przybył do Lubartowa z **Przeworska** i dnia **7 listopada 1773 r.** (akt nr 995) poślubił w kościele św. Anny **Mariannę Sopczankę**.
* **Najstarszy udokumentowany przodek metrykalnie:** **Józef i Marianna Romańscy** ze wsi Łucka – rodzice Wawrzyńca Romańskiego ochrzczonego **30 lipca 1754 r.** (za panowania króla Augusta III Sasa).
* **5×pradziadek Wójtem Miasta Lubartowa (1809–1810) i 300 lat w ratuszu (od 1725 r.!):** W staropolskich *Księgach wieczystych miasta Lewartowa i Lubartowa* (`35/43/0/1`, księgi nr 5, 7, 8, 9 i 10) odnaleziono własnoręczny podpis 5×pradziadka **Łukasza Kosiarskiego (1776–1841)**: ***„Łukasz Kosiarski Wuit miasta Lubartowa”*** (oraz jego 1. żonę **Rozalię** i trzy zakupy nieruchomości z 1809–1810 r.)! Kwerenda cofnęła ślady rodziny aż do **4 stycznia 1725 r. w dawnym Lewartowie** (folwark **Matyasa Danielkowicza** i **Burmistrz Józef Danielkowic**), a także ujawniła **Ławnika Jakuba Dziedzica (1744)**, **żołnierza Stanisława Wielickiego (1752)**, **Burmistrza Kazimierza Kosiarskiego (1752)**, **Landwójta Piotra Danielkiewicza (1773)**, **Pisarza Jana Józefa Kosiarskiego (1773–1808)** oraz **Burmistrza Jana i Landwójta Kazimierza Danielkiewiczów (1809)**.
* **Korekta paleograficzna nazwiska panieńskiego:** W akcie ślubu z 1919 r. (akt 52) matką Wacława Stępińskiego była **Marianna z domu Kosiarska** (ur. 1863, akt 177; ślub z Janem Stępińskim w 1882 r., akt 44, wnuczka Wójta Łukasza Kosiarskiego!), a nie *Końska* – co otworzyło całą gałąź Kosiarskich (w księgach wieczystych Lubartowa od **1755 r.**, a w metrykach od ślubu Szymona Kosiarskiego z Agnieszką Wielicką **12 lutego 1764 r.**!).
* **Niezwykła historia Wawrzyńca Podleśnego (1857–1929):** Gospodarz z Zagród Lubartowskich żenił się trzykrotnie (1879 Feliksa Chrust, **1893 w Konopnicy Aleksandra Zienkiewicz**, 1903 Wiktoria Śniadecka z d. Lalka). Aleksandra zmarła w **1902 r.** (akt 215), gdy mała Wanda miała zaledwie 4 lata.

---

## 📂 Struktura Projektu

```text
genealogia-stepinscy/
├── README.md                    # Główny opis projektu i instrukcja
├── index.html                   # Interaktywna aplikacja drzewa genealogicznego (10 pokoleń, wyszukiwarka, groby)
├── brain/                       # Baza wiedzy i pamięć trwała projektu (Brain)
│   ├── drzewo.md                # Pełne zestawienie 10 pokoleń (I–X), rodzeństwa i diagram Mermaid
│   ├── zrodla.md                # Katalog ponad 40 aktów metrykalnych (1754–1929) i mapa 7 grobów w Lubartowie
│   ├── kontekst_historyczny.md  # Historia przybycia z Przeworska (1773), Zagród, cechu murarzy i Lisowa
│   └── plan_badan.md            # Ostatnie otwarte zagadki (rodzice Aleksandry Zienkiewicz, linia Wiącków, 1941 r.)
└── data/                        # Pliki danych genealogicznych
    ├── rodzina.ged              # Plik GEDCOM 5.5.1 (10 pokoleń – gotowy do importu w MyHeritage / Gramps / Ancestry)
    └── osoby.json               # Ustrukturyzowana baza danych wszystkich przodków i rodzeństwa w formacie JSON
```

---

## 🚀 Jak korzystać z projektu?

1. **Interaktywna aplikacja (`index.html`):**  
   Kliknij dwukrotnie plik `index.html` w Finderze, aby otworzyć go w przeglądarce. Możesz przełączać zakładki (*Drzewo Pokoleń I–X*, *Katalog Metryk 1754–1929*, *Mapa Grobów*), filtrować nazwiska i klikać dowolnego przodka.
2. **Import do programów genealogicznych (`data/rodzina.ged`):**  
   Wgraj plik `rodzina.ged` do programu **Gramps**, **MyHeritage**, **MacFamilyTree** lub **Ancestry** – załaduje od razu całe 10-pokoleniowe drzewo wraz z datami i miejscami.
3. **Obszar roboczy IDE:**  
   Ustaw folder `/Users/piotrszymanski/.gemini/antigravity/scratch/genealogia-stepinscy` jako aktywny **Workspace** w Antigravity IDE.
