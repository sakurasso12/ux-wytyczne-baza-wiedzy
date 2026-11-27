# 03. Typografia i czytelność

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| TYP-01 | Rozmiar tekstu głównego | min. **16 px** (domyślny rozmiar przeglądarek); GOV.UK stosuje 19 px na desktopie | GOV.UK Design System – Type scale; MDN `font-size` | DevTools → Computed |
| TYP-02 | Interlinia | min. **1,5** dla tekstu ciągłego | WCAG 1.4.8 Visual Presentation (AAA), 1.4.12 Text Spacing (AA) | Computed `line-height` |
| TYP-03 | Odstępy ustawiane przez użytkownika nie psują układu | Strona działa przy: interlinii 1,5, odstępie akapitów 2× rozmiar, odstępie liter 0,12 em, wyrazów 0,16 em | WCAG 1.4.12 Text Spacing (AA) | Bookmarklet „Text spacing” (Steve Faulkner) |
| TYP-04 | Długość wiersza | **50–75 znaków** (max. 80) | Baymard Institute; WCAG 1.4.8 (AAA, ≤ 80 znaków) | `max-width: 65ch` |
| TYP-05 | Bez justowania tekstu | Wyrównanie do lewej (dla LTR) | WCAG 1.4.8 (AAA); GOV.UK – dysleksja | Ocena wizualna |
| TYP-06 | Ograniczenie wersalików, kursywy, podkreśleń | Bez długich fragmentów pisanych WERSALIKAMI lub kursywą | GOV.UK „Dos and don’ts – dyslexia” | Ocena wizualna |
| TYP-07 | Powiększenie do 200% bez utraty treści | Rozmiary w `rem/em`, brak `user-scalable=no` i `maximum-scale=1` | WCAG 1.4.4 Resize Text (AA) | `Ctrl` + `+` do 200% |
| TYP-08 | Czytelny, wczytany krój pisma | Krój bezszeryfowy albo dobrze zhintowany; zadeklarowany `font-family` z fallbackami; nie zostawiać domyślnego „Times New Roman” | Smashing Magazine / web.dev „Best practices for fonts” | DevTools → Computed `font-family` |
| TYP-09 | Hierarchia typograficzna | Wyraźna różnica rozmiaru i wagi między poziomami nagłówków; jedna skala (np. 1,25) | Material Design 3 Type scale | Ocena wizualna |

**Źródła:** WCAG 2.2; Baymard Institute „Readability: The Optimal Line Length” (https://baymard.com/blog/line-length-readability); GOV.UK Design System (https://design-system.service.gov.uk/styles/type-scale/); web.dev Fonts (https://web.dev/learn/performance/optimize-web-fonts).
