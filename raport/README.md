# Przykład użycia bazy: audyt strony-portfolio z personą

- **Persona:** Marta Kowalczyk, 31 lat, IT recruiterka – w ciągu minuty ocenia kandydata na staż frontend (laptop w pracy, telefon wieczorem).
- **Ścieżka:** Start → About → Skills → Portfolio + GitHub → Kontakt, a potem to samo na telefonie (390 px) – 9 kroków, zrzut na każdym.
- **Wynik:** 15 błędów (3 krytyczne, 6 wysokich, 4 średnie, 2 niskie), suma wag 40.

Pełny raport ze zrzutami, listą błędów, wagami i poprawkami: [Raport_UX_persona_portfolio_Shevchuk.pdf](Raport_UX_persona_portfolio_Shevchuk.pdf)

| Waga | Najważniejsze błędy | Wytyczne |
|---|---|---|
| 4 | Linki menu: kontrast 1,41 : 1 | KOL-01, KOL-05 |
| 4 | Przyciski „My Guthub” nic nie robią – brak linku do kodu | INT-02, INT-03 |
| 4 | Brak wersji mobilnej: strona ma ~1032 px przy ekranie 390 px | RWD-01, RWD-03, RWD-04 |
| 3 | Tytuły sekcji 1,90 : 1, karty 3,71 : 1 | KOL-01, KOL-02 |
| 3 | 9 z 16 obrazów bez `alt`; menu znika po przewinięciu; literówki | DOS-01, NAW-02, TRE-05 |
