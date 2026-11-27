# 07. Interakcje, przyciski i elementy dotykowe

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| INT-01 | Minimalny rozmiar celu | min. **24 × 24 px** (AA); zalecane **44 × 44 pt** (Apple HIG) / **48 × 48 dp** (Material) | WCAG 2.5.8 Target Size (Minimum) (AA), 2.5.5 (AAA 44 × 44) | DevTools – wymiary elementu |
| INT-02 | Przycisk wygląda na klikalny i coś robi | Każdy przycisk ma działanie; martwe przyciski usunąć | NN/g „Clickable Elements: Visual Signifiers” | Kliknij każdy przycisk |
| INT-03 | Link vs przycisk | Przejście do adresu = `<a href>`; akcja na stronie = `<button>` | WCAG 4.1.2; MDN | Kod |
| INT-04 | Stany interakcji | `:hover`, `:focus-visible`, `:active`, `disabled` rozróżnialne | WCAG 2.4.7; Material 3 States | Test myszą i klawiaturą |
| INT-05 | Natychmiastowa informacja zwrotna | Reakcja interfejsu < **400 ms** (próg Doherty’ego); przy dłuższych akcjach wskaźnik postępu | Laws of UX – Doherty Threshold; NN/g heurystyka 1 | Test |
| INT-06 | Prawo Fittsa | Główne akcje duże i blisko miejsca, gdzie jest uwaga / kciuk | Laws of UX – Fitts’s Law | Ocena |
| INT-07 | Prawo Hicka | Mniej równorzędnych opcji = szybsza decyzja; jedna akcja główna na widok | Laws of UX – Hick’s Law | Ocena |
| INT-08 | Karuzele / slidery | Sterowanie klawiaturą, widoczny stan (np. 2/7), brak automatycznego przewijania albo możliwość pauzy; opis slajdów | WCAG 2.2.2 (A); W3C WAI Carousels Tutorial; NN/g „Carousels” | Test klawiaturą |

**Źródła:** WCAG 2.2; Apple Human Interface Guidelines – Layout; Material Design 3 – Accessibility; Laws of UX; W3C WAI Tutorials (https://www.w3.org/WAI/tutorials/carousels/).
