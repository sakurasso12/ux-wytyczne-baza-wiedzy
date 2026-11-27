# 10. Obrazy i media

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| MED-01 | Tekst alternatywny opisuje sens | Np. „Zrzut ekranu strony piekarni – sekcja hero” zamiast „image” | WCAG 1.1.1; W3C WAI „An alt Decision Tree” | Kod |
| MED-02 | Wymiary obrazów | Atrybuty `width`/`height` (liczby, bez „px”) zapobiegają przesunięciom układu | web.dev „Optimize CLS” | Lighthouse |
| MED-03 | Nowoczesne formaty i rozmiar | WebP/AVIF, rozmiar dopasowany do wyświetlania, `srcset` | web.dev „Serve images in modern formats” | Lighthouse |
| MED-04 | Leniwe ładowanie | `loading="lazy"` dla obrazów poniżej pierwszego ekranu | web.dev „Browser-level image lazy loading” | Kod |
| MED-05 | Animowany GIF → wideo | Długie GIF-y zamieniać na `<video autoplay muted loop playsinline>` z przyciskiem pauzy (mniejsze pliki + NEU-02) | web.dev „Replace animated GIFs with video” | Lighthouse |
| MED-06 | Napisy do wideo z dźwiękiem | Napisy / transkrypcja | WCAG 1.2.2 Captions (A) | Ocena |
| MED-07 | Zdjęcie osoby w portfolio/CV | Prawdziwe zdjęcie autora albo neutralna grafika, z prawami do użycia | NN/g „Photos as Web Content”; prawo autorskie | Ocena |

**Źródła:** WCAG 2.2; W3C WAI (https://www.w3.org/WAI/tutorials/images/decision-tree/); web.dev (https://web.dev/articles/optimize-cls, https://web.dev/articles/replace-gifs-with-videos).
