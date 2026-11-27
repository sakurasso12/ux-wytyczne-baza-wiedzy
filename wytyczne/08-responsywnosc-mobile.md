# 08. Responsywność i urządzenia mobilne

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| RWD-01 | Brak przewijania w poziomie | Treść mieści się przy szerokości **320 CSS px** (odpowiada 1280 px przy 400% zoomu) | WCAG 1.4.10 Reflow (AA) | DevTools → Device toolbar 320 px |
| RWD-02 | Meta viewport | `<meta name="viewport" content="width=device-width, initial-scale=1">`, bez blokowania zoomu | WCAG 1.4.4; MDN | Kod |
| RWD-03 | Obrazy elastyczne | `max-width: 100%; height: auto;`, bez sztywnych szerokości w px w atrybutach HTML bez CSS | MDN Responsive images | Wąski ekran |
| RWD-04 | Menu na telefonie | Menu mieści się albo zwija (przycisk z etykietą „Menu”); wszystkie pozycje osiągalne | NN/g „Hamburger Menus and Hidden Navigation” | Test na 375 px |
| RWD-05 | Układ jednokolumnowy na wąskich ekranach | Karty/siatki przechodzą w 1 kolumnę; tekst nie łamie się co słowo | Material 3 Layout – window size classes (compact < 600 dp) | Test na 375 px |
| RWD-06 | Orientacja nie jest zablokowana | Działa w pionie i poziomie | WCAG 1.3.4 Orientation (AA) | Obrót urządzenia |
| RWD-07 | Treść i funkcje takie same jak na desktopie | Bez ukrywania istotnych informacji na mobile | NN/g „Mobile UX” | Porównanie |

**Źródła:** WCAG 2.2; MDN (https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag); NN/g (https://www.nngroup.com/articles/hamburger-menus/); Material Design 3 – Window size classes.
