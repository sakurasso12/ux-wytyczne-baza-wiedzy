# 01. Dostępność – WCAG 2.2 (podstawa prawna i techniczna)

> W UE strony instytucji publicznych muszą spełniać WCAG na poziomie AA (dyrektywa (UE) 2016/2102, w Polsce ustawa z 4 kwietnia 2019 o dostępności cyfrowej). Od 28.06.2025 obowiązuje też Europejski Akt o Dostępności (dyrektywa (UE) 2019/882) dla wielu usług komercyjnych, w tym e-commerce. Cel minimalny: **WCAG 2.2 AA**.

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| DOS-01 | Każdy obraz niosący treść ma tekst alternatywny | `alt` opisuje treść/funkcję; obraz dekoracyjny ma `alt=""` | WCAG 1.1.1 Non-text Content (A) | DevTools / axe: `img:not([alt])` |
| DOS-02 | Całą stronę da się obsłużyć klawiaturą | Każdy link, przycisk i pole osiągalne `Tab`, aktywowane `Enter`/`Spacja`; brak „pułapek” | WCAG 2.1.1 Keyboard (A), 2.1.2 No Keyboard Trap (A) | Przejdź stronę samym klawiszem `Tab` |
| DOS-03 | Fokus jest widoczny | Wyraźny obrys elementu z fokusem (np. `outline: 3px solid`), nie usuwać `outline` bez zamiennika | WCAG 2.4.7 Focus Visible (AA), 2.4.11 Focus Not Obscured (AA) | `Tab` – czy zawsze widać, gdzie jesteś |
| DOS-04 | Kolejność fokusu jest logiczna | Zgodna z kolejnością czytania; bez dodatnich `tabindex` | WCAG 2.4.3 Focus Order (A) | `Tab` przez całą stronę |
| DOS-05 | Elementy mają dostępne nazwy i role | Przycisk-ikona ma `aria-label`; do nawigacji używaj `<a href>`, do akcji `<button>` | WCAG 4.1.2 Name, Role, Value (A), 2.5.3 Label in Name (A) | Drzewo dostępności w DevTools |
| DOS-06 | Struktura semantyczna | Jeden `<h1>`, hierarchia nagłówków bez przeskoków, landmarki `header/nav/main/footer` | WCAG 1.3.1 Info and Relationships (A), 2.4.6 Headings and Labels (AA) | Rozszerzenie HeadingsMap / axe |
| DOS-07 | Język strony jest określony | `<html lang="pl">` (lub właściwy) | WCAG 3.1.1 Language of Page (A) | Kod źródłowy |
| DOS-08 | Strona ma opisowy tytuł | `<title>` mówi, czego dotyczy strona | WCAG 2.4.2 Page Titled (A) | Karta przeglądarki |
| DOS-09 | Możliwość pominięcia powtarzalnych bloków | Link „Przejdź do treści” albo landmarki | WCAG 2.4.1 Bypass Blocks (A) | `Tab` na początku strony |
| DOS-10 | Cel linku wynika z jego tekstu | Bez „kliknij tutaj”, „więcej” bez kontekstu | WCAG 2.4.4 Link Purpose (A) | Lista linków w czytniku ekranu |
| DOS-11 | Komunikaty statusu są ogłaszane | `role="status"` / `aria-live` dla potwierdzeń i błędów | WCAG 4.1.3 Status Messages (AA) | Czytnik ekranu (NVDA / VoiceOver / Orca) |
| DOS-12 | Treść przy najechaniu/fokusie da się zamknąć i nie znika sama | Tooltipy: zamykane `Esc`, nie znikają przy najechaniu na nie | WCAG 1.4.13 Content on Hover or Focus (AA) | Test myszą i klawiaturą |

**Skala problemu:** raport WebAIM Million 2024 – na 95,9% z miliona stron głównych wykryto błędy WCAG; najczęstszy był zbyt niski kontrast tekstu (81% stron) i brak tekstu alternatywnego.

**Źródła:** W3C WCAG 2.2 (https://www.w3.org/TR/WCAG22/), Understanding WCAG 2.2 (https://www.w3.org/WAI/WCAG22/Understanding/), WebAIM Million 2024 (https://webaim.org/projects/million/2024), ustawa o dostępności cyfrowej (Dz.U. 2019 poz. 848).
