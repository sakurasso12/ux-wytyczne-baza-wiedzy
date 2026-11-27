# Checklista audytu UX i dostępności

Przejdź listę dla każdego ekranu / sekcji strony. Dla każdego niespełnionego punktu zapisz błąd z **wagą**, zrzutem ekranu i proponowaną poprawką.

## Skala wag

| Waga | Nazwa | Znaczenie |
|---|---|---|
| **4** | Krytyczny | Uniemożliwia wykonanie zadania albo wyklucza grupę użytkowników (np. brak kontrastu menu, niedziałający kluczowy przycisk, układ rozsypany na telefonie) |
| **3** | Wysoki | Mocno utrudnia zadanie albo łamie WCAG A/AA |
| **2** | Średni | Spowalnia, frustruje, obniża zaufanie |
| **1** | Niski | Kosmetyka, dobre praktyki |

Wynik ekranu = suma wag błędów (im mniej, tym lepiej). Poprawki priorytetyzuj od wagi 4.

## 1. Pierwsze wrażenie (5 sekund)
- [ ] Wiadomo, czyja / czego dotyczy strona i co można na niej zrobić – `TRE-02`, `DOS-08`
- [ ] Jest jedna wyraźna akcja główna – `PRA-03`, `INT-07`
- [ ] Brak migotania, autoodtwarzanego dźwięku i wyskakujących okien – `NEU-01`, `NEU-04`, `NEU-05`

## 2. Nawigacja
- [ ] Menu spójne i zawsze osiągalne (sticky / „do góry”) – `NAW-01`, `NAW-02`
- [ ] Widać, w której sekcji jestem – `NAW-03`
- [ ] Logo prowadzi na początek, kontakt łatwy do znalezienia – `NAW-05`, `NAW-07`

## 3. Treść i czytelność
- [ ] Kontrast tekstu ≥ 4,5 : 1 (duży ≥ 3 : 1) – `KOL-01`, `KOL-02`
- [ ] Tekst ≥ 16 px, interlinia ≥ 1,5, wiersz 50–75 znaków – `TYP-01`, `TYP-02`, `TYP-04`
- [ ] Krój pisma zadeklarowany i czytelny – `TYP-08`
- [ ] Brak literówek, prosty i konkretny język – `TRE-01`, `TRE-05`, `TRE-06`
- [ ] Struktura nagłówków logiczna, jeden `h1` – `DOS-06`

## 4. Interakcje
- [ ] Każdy przycisk działa i mówi, co robi – `INT-02`, `FOR-08`, `DOS-10`
- [ ] Linki to `<a href>`, akcje to `<button>`, ikony mają etykiety – `INT-03`, `DOS-05`
- [ ] Cele dotykowe ≥ 24 × 24 px (zalecane 44–48) – `INT-01`
- [ ] Obsługa klawiaturą + widoczny fokus – `DOS-02`, `DOS-03`
- [ ] Karuzele: sterowanie, stan, pauza – `INT-08`

## 5. Formularze (jeśli są)
- [ ] Widoczne etykiety, jedna kolumna – `FOR-01`, `FOR-02`
- [ ] Konkretne błędy przy polach, dane nie znikają – `FOR-04`, `FOR-05`
- [ ] Potwierdzenie wysłania – `FOR-09`

## 6. Obrazy i media
- [ ] Tekst alternatywny dla obrazów z treścią – `DOS-01`, `MED-01`
- [ ] Animacje/GIF-y z pauzą, respektowanie `prefers-reduced-motion` – `NEU-02`, `NEU-03`, `MED-05`
- [ ] Wymiary i formaty obrazów zoptymalizowane – `MED-02`, `MED-03`, `MED-04`

## 7. Telefon (375 px i 320 px)
- [ ] Brak przewijania w poziomie – `RWD-01`
- [ ] Menu mieści się lub zwija – `RWD-04`
- [ ] Układ w jednej kolumnie, obrazy elastyczne – `RWD-03`, `RWD-05`
- [ ] Zoom nie jest zablokowany – `RWD-02`, `TYP-07`

## 8. Wydajność
- [ ] LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1 – `WYD-01…03`

## Szablon zapisu błędu

| Nr | Ekran / krok | Błąd | Wytyczna (ID) | Waga | Dowód (zrzut / pomiar) | Proponowana poprawka |
|---|---|---|---|---|---|---|
