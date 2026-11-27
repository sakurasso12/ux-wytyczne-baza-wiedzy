# 02. Kolor i kontrast

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| KOL-01 | Kontrast tekstu zwykłego | min. **4,5 : 1** (AA); **7 : 1** dla AAA | WCAG 1.4.3 (AA), 1.4.6 (AAA) | WebAIM Contrast Checker, DevTools (Inspect → contrast) |
| KOL-02 | Kontrast dużego tekstu | min. **3 : 1** dla tekstu ≥ 24 px albo ≥ 18,66 px pogrubionego | WCAG 1.4.3 (AA) | jw. |
| KOL-03 | Kontrast elementów interfejsu i grafik | min. **3 : 1** dla obramowań pól, ikon, stanów fokusu względem tła | WCAG 1.4.11 Non-text Contrast (AA) | jw. |
| KOL-04 | Kolor nie jest jedynym nośnikiem informacji | Błąd = kolor + ikona + tekst; link w tekście = kolor + podkreślenie | WCAG 1.4.1 Use of Color (A) | Podgląd w skali szarości / symulator daltonizmu (DevTools → Rendering → Emulate vision deficiencies) |
| KOL-05 | Domyślne kolory linków przeglądarki nie zostają przypadkiem | Linki mają zaprojektowany kolor spełniający KOL-01 na danym tle (domyślny `#0000EE` na ciemnym tle ma ~1,4 : 1) | WCAG 1.4.3 | Inspekcja stylów `a` |
| KOL-06 | Ograniczona, spójna paleta | 1 kolor akcentu dla akcji głównych, kolory semantyczne (błąd, sukces) używane konsekwentnie | GOV.UK „Dos and don’ts – autism: use simple colours”; Material Design 3 Color system | Przegląd stylów / tokenów |
| KOL-07 | Unikanie jaskrawych, kontrastujących zestawień i intensywnych wzorów | Bez neonów obok siebie, pasków i szachownic w tle | GOV.UK „Dos and don’ts – autism: don’t use bright contrasting colours”; prezentacja „Autyzm i neurodywergencja” | Ocena wizualna |
| KOL-08 | Tryb ciemny i jasny | Respektowanie `prefers-color-scheme`, oba motywy spełniają KOL-01…03 | MDN `prefers-color-scheme`; prezentacja (Key Features: dark mode) | DevTools → Rendering → Emulate CSS media |

**Źródła:** WCAG 2.2; WebAIM Contrast Checker (https://webaim.org/resources/contrastchecker/); GOV.UK Accessibility posters (https://accessibility.blog.gov.uk/2016/09/02/dos-and-donts-on-designing-for-accessibility/); MDN Web Docs.
