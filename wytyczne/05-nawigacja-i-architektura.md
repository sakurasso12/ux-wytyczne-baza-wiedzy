# 05. Nawigacja i architektura informacji

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| NAW-01 | Spójna nawigacja | Menu w tym samym miejscu i kolejności na każdej stronie / sekcji | WCAG 3.2.3 Consistent Navigation (AA) | Przegląd stron |
| NAW-02 | Nawigacja zawsze dostępna na długich stronach jednostronicowych | Przyklejony nagłówek (`position: sticky`) albo przycisk „do góry” | NN/g „Sticky Headers: 5 Ways to Make Them Better” (2017) | Przewiń stronę w dół |
| NAW-03 | Wskazanie bieżącego miejsca | Aktywny element menu oznaczony wizualnie i `aria-current` | NN/g heurystyka 1 „Visibility of system status” | Ocena wizualna |
| NAW-04 | Etykiety menu zrozumiałe | Słowa użytkownika, nie żargon; do 7 pozycji w menu głównym | NN/g „Menu Design Checklist”; heurystyka 2 | Test sortowania kart |
| NAW-05 | Logo prowadzi do strony głównej | Link z logo na początek | NN/g „Homepage Design Principles” | Klik w logo |
| NAW-06 | Przewidywalne zachowanie | Fokus ani wpisanie danych nie zmienia nagle kontekstu | WCAG 3.2.1 On Focus (A), 3.2.2 On Input (A) | Test interakcji |
| NAW-07 | Kontakt łatwy do znalezienia | Kontakt w nawigacji i stopce, w tym samym miejscu | WCAG 3.2.6 Consistent Help (A) | Przegląd |
| NAW-08 | Jakob’s Law | Stosuj konwencje znane z innych serwisów (menu u góry, logo lewo, koszyk prawo) | Laws of UX – Jakob’s Law (J. Yablonski) | Porównanie z konkurencją |

**Źródła:** WCAG 2.2; NN/g (https://www.nngroup.com/articles/sticky-headers/, https://www.nngroup.com/articles/ten-usability-heuristics/); Laws of UX (https://lawsofux.com/).
