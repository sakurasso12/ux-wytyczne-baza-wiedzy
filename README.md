# Baza wiedzy: wytyczne UX i dostępności stron internetowych

Repozytorium zbiera **dokładne, sprawdzalne wytyczne** projektowania stron internetowych – dobre praktyki UX, zalecenia dotyczące czytelności i formularzy oraz wymagania dostępności (WCAG 2.2) – z powołaniem na sprawdzone źródła. Każda wytyczna ma identyfikator, konkretną wartość (np. kontrast 4,5 : 1, cel dotykowy 24 × 24 px), źródło i sposób weryfikacji.

Autor: Vladyslav Shevchuk · Projektowanie UI/UX (prowadzący: P. Nowak) · listopad 2026

## Mapa wiedzy

```mermaid
mindmap
  root((UX strony WWW))
    Dostępność
      01 WCAG 2.2 – podstawy
      02 Kolor i kontrast
      09 Ruch, dźwięk, neuroróżnorodność
    Treść
      03 Typografia i czytelność
      04 Treść i język
      10 Obrazy i media
    Struktura i interakcja
      05 Nawigacja i architektura
      06 Formularze
      07 Interakcje i elementy dotykowe
    Kontekst techniczny
      08 Responsywność i mobile
      11 Wydajność
    Teoria
      12 Heurystyki i prawa UX
```

## Jak korzystać z bazy

| Chcę… | Zacznij od | Prefiks ID |
|---|---|---|
| sprawdzić, czy strona spełnia minimum prawne (WCAG AA) | [01 Dostępność – WCAG](wytyczne/01-dostepnosc-wcag.md) | `DOS` |
| dobrać kolory / sprawdzić kontrast | [02 Kolor i kontrast](wytyczne/02-kolor-i-kontrast.md) | `KOL` |
| poprawić czytelność tekstu | [03 Typografia](wytyczne/03-typografia-i-czytelnosc.md), [04 Treść i język](wytyczne/04-tresc-i-jezyk.md) | `TYP`, `TRE` |
| zaprojektować menu i układ strony | [05 Nawigacja](wytyczne/05-nawigacja-i-architektura.md) | `NAW` |
| zaprojektować formularz | [06 Formularze](wytyczne/06-formularze.md) | `FOR` |
| ustalić rozmiary przycisków, zachowanie karuzel | [07 Interakcje](wytyczne/07-interakcje-i-elementy-dotykowe.md) | `INT` |
| przygotować wersję na telefon | [08 Responsywność](wytyczne/08-responsywnosc-mobile.md) | `RWD` |
| projektować dla osób neuroatypowych (autyzm, ADHD) | [09 Ruch, dźwięk, neuroróżnorodność](wytyczne/09-ruch-dzwiek-i-neuroroznorodnosc.md) | `NEU` |
| dodać zdjęcia, GIF-y, wideo | [10 Obrazy i media](wytyczne/10-obrazy-i-media.md) | `MED` |
| przyspieszyć stronę | [11 Wydajność](wytyczne/11-wydajnosc.md) | `WYD` |
| uzasadnić decyzję teorią | [12 Heurystyki i prawa UX](wytyczne/12-heurystyki-i-prawa-ux.md) | `HEU`, `PRA` |

**Audyt strony krok po kroku:** [CHECKLIST.md](CHECKLIST.md) – lista kontrolna z wagami błędów, oparta na identyfikatorach z bazy.
**Pełna lista źródeł:** [ZRODLA.md](ZRODLA.md).
**Przykład użycia:** [raport/](raport/) – audyt mojej strony-portfolio z personą i checklistą.
**Skill dla agentów AI:** [skill/ux-audit/SKILL.md](skill/ux-audit/SKILL.md) – checklista jako polecenie, które wykonuje cały audyt jedną komendą.

## Konwencja wpisu

Każdy plik w `wytyczne/` to tabela o kolumnach:

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|

- **ID** – prefiks obszaru + numer (np. `KOL-01`); używany w checkliście i raportach.
- **Dokładne wymaganie** – mierzalna wartość albo jednoznaczna reguła.
- **Kryterium / źródło** – numer kryterium WCAG albo publikacja (NN/g, GOV.UK, Baymard, web.dev, W3C, MDN…).
- **Jak sprawdzić** – narzędzie lub test, który pozwala zweryfikować wytyczną.

## Struktura repozytorium

```
.
├── README.md              ← jesteś tutaj (mapa i instrukcja)
├── CHECKLIST.md           ← lista kontrolna z wagami
├── ZRODLA.md              ← bibliografia
├── wytyczne/              ← 12 plików z wytycznymi według obszarów
├── raport/                ← przykładowy audyt (persona + checklista)
└── skill/ux-audit/        ← checklista jako skill dla agentów AI
```
