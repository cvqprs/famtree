# Projekt Genealogiczny: Ród Stępińskich, Podleśnych, Danielkiewiczów i Wiącków (1676–2026)

Kompletne repozytorium genealogiczne dokumentujące **12 udokumentowanych pokoleń przodków** (**350 lat ciągłej historii** od ślubu w Lewartowie z **1676 roku**!) z rodów **Stępińskich, Podleśnych, Kosiarskich, Wiącków, Urbanów, Danielkiewiczów, Zienkiewiczów, Pytysiów, Dziedziców, Romańskich, Wielickich i Krupów** z Lubartowa, Zagród Lubartowskich, Łuckiej oraz Lisowa.

---

## 🏆 Najważniejsze ustalenia projektu

* **12 udokumentowanych pokoleń (350 lat ciągłości: 1676–2026):** Najstarsza bezpośrednia linia została spięta na podstawie metryk i aktów zgonu aż do **1676 roku** (ślub **Stanisława Danielkiewicza i Zofii Moskal**, akt 319) oraz najstarszej księgi miejskiej Lewartowa z **1641 r.** (*Wojciech Juka*).
* **Skąd wziął się cech murarzy (`mularzy`) w rodzinie:** Pradziadkowie i prapradziadkowie Stępińscy byli słynnymi murarzami, podczas gdy Paweł Stępiński (*1785, †1837) był **szewcem**. Bezpośrednie skany zgonów z **1838 (akt 58)** i **1842 r. (akt 75)** udowodniły, że murarzami byli już **Jan Danielkiewicz (*1780, †1838)** oraz jego syn **Franciszek Danielkiewicz (*1801, †1842)** — tradycję murarską wniosła do Stępińskich **Karolina Danielkiewicz (*1828)**, wychodząc w 1846 r. za **Ludwika Stępińskiego**!
* **Protoplasta lubartowskich Stępińskich i wcześniejsi krewni (`1709–1773`):** **Walenty Stępiński** przybył do Lubartowa z **Przeworska** i dnia **7 listopada 1773 r.** (akt nr 995) poślubił w kościele św. Anny **Mariannę Sopczankę** (silny trop chrztu *Marianny Sopel* z 25.02.1750 w Nasutowie, par. Krasienin). Wcześniejsze indeksy ujawniły jednak krewnych *Stępińskich/Stępkowskich* w Lubartowie już w l. **1709–1753** (ślub *Józefa Stępińskiego × Katarzyny Sibicowskiej* 28.01.1725).
* **5×pradziadek Wójtem Miasta Lubartowa (1809–1810) i elita ratusza:** W staropolskich *Księgach wieczystych miasta Lewartowa i Lubartowa* (`35/43/0/1`) odnaleziono własnoręczny podpis 5×pradziadka **Łukasza Kosiarskiego (1776–1841)** (*„Łukasz Kosiarski Wuit miasta Lubartowa”*) oraz jego 1. żonę **Rozalię z Borzęckich** (†02.08.1819 akt 100), a także **Burmistrza Kwartalnego Jana Danielkiewicza (1809–1810)**, **Landwójta Piotra Danielkiewicza (1773–1774)**, przodków **Ignacego Danielkiewicza (*1687, wyst. 1727)**, **Burmistrza Kazimierza Kosiarskiego (1752)**, **Ławnika Jakuba Dziedzica (1744)** oraz **żołnierza Stanisława Wielickiego i Agnieszkę** (rodziców 6×prababci Agnieszki Wielickiej *1745/2162, †10.02.1816/5, żony **Szymona Kosiarskiego *ok. 1738, †23.07.1820/106 w wieku 82 lat**).
* **Mapa 12 Grobów Rodzinnych i linia Babci Heli od 1665 r.:** Do 9 grobów Stępińskich, Podleśnych i Wiącków dołączyły groby Kosiarskich **`I/406`**, **`I/399`** i **`II/58`**, a XVII-wieczne indeksy Babci Heli sięgnęły lat **1665–1704** (Wiąckowie 1675, Sochowie 1676, Kubikowie Brzeziny 1679, Urbanowie Baranówka 1704).

---

## 📂 Struktura Projektu

```text
genealogia-stepinscy/
├── README.md                    # Główny opis projektu i instrukcja
├── index.html                   # Interaktywna aplikacja drzewa genealogicznego (12 pokoleń, 110+ metryk, 12 grobów)
├── stepinscy-podlesni.html      # Kronika rodzinna Stępińskich, Podleśnych, Danielkiewiczów i Kosiarskich
├── babcia-hela.html             # Kronika rodzinna gałęzi Babci Heli z d. Wiącek (Lisów / Baranówka / Brzeziny)
├── brain/                       # Baza wiedzy i pamięć trwała projektu (Brain)
│   ├── drzewo.md                # Pełne zestawienie 12 pokoleń (I–XII, 1676–2026) i diagram Mermaid
│   ├── zrodla.md                # Katalog aktów metrykalnych (1641–1941) i mapa 12 grobów w Lubartowie
│   ├── kontekst_historyczny.md  # Historia przybycia z Przeworska (1773), ratusza, cechu murarzy i Lisowa
│   └── plan_badan.md            # Podsumowanie kwerend z 17.12.2026 i ewentualne dalsze tropy (AAL / Konopnica)
└── data/                        # Pliki danych genealogicznych
    ├── rodzina.ged              # Plik GEDCOM 5.5.1 (98 osób, 48 rodzin, 12 pokoleń)
    └── osoby.json               # Ustrukturyzowana baza danych w formacie JSON

## 🚀 Jak korzystać z projektu?

1. **Interaktywna aplikacja (`index.html`):**  
   Kliknij dwukrotnie plik `index.html` w Finderze, aby otworzyć go w przeglądarce. Możesz przełączać zakładki (*Drzewo Pokoleń I–XII*, *Katalog Metryk*, *Mapa 12 Grobów*), filtrować nazwiska i klikać dowolnego przodka.
2. **Import do programów genealogicznych (`data/rodzina.ged`):**  
   Wgraj plik `rodzina.ged` do programu **Gramps**, **MyHeritage**, **MacFamilyTree** lub **Ancestry** – załaduje od razu całe 12-pokoleniowe drzewo (98 osób) wraz z datami i miejscami.
3. **Obszar roboczy IDE:**  
   Ustaw folder `/Users/piotrszymanski/.gemini/antigravity/scratch/genealogia-stepinscy` jako aktywny **Workspace** w Antigravity IDE.
