# 09. Ruch, dźwięk, bodźce – projektowanie dla neuroróżnorodności

Osoby w spektrum autyzmu, z ADHD czy zaburzeniami lękowymi często mają nadwrażliwość sensoryczną: jaskrawe kolory, ruch, migotanie i nagłe dźwięki mogą prowadzić do przeciążenia. Projektujemy tak, by bodźców było mało, a użytkownik miał nad nimi kontrolę.

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| NEU-01 | Brak migotania | Nic nie miga częściej niż **3 razy na sekundę** | WCAG 2.3.1 Three Flashes (A); prezentacja – padaczka jako choroba współistniejąca | Ocena / PEAT |
| NEU-02 | Ruch da się zatrzymać | Każda animacja trwająca > **5 s** (karuzele, marquee, GIF) ma pauzę / stop / ukrycie | WCAG 2.2.2 Pause, Stop, Hide (A) | Ocena |
| NEU-03 | Respektowanie „ogranicz ruch” | `@media (prefers-reduced-motion: reduce)` wyłącza animacje wejścia, paralaksę, autoodtwarzanie | WCAG 2.3.3 Animation from Interactions (AAA); MDN | DevTools → Rendering → Emulate reduced motion |
| NEU-04 | Brak dźwięku bez zgody | Dźwięk > 3 s ma pauzę/wyciszenie; najlepiej brak autoodtwarzania | WCAG 1.4.2 Audio Control (A); prezentacja – nadwrażliwość słuchowa | Ocena |
| NEU-05 | Przewidywalność | Brak wyskakujących okien przerywających zadanie, brak limitów czasu | WCAG 2.2.1 Timing Adjustable (A), 2.2.4 Interruptions (AAA) | Ocena |
| NEU-06 | Ustawienia po stronie użytkownika | Rozmiar tekstu, motyw jasny/ciemny, ograniczenie ruchu – zapamiętywane | Prezentacja „Best Practices for Digital Accessibility – customizable settings” | Ocena |
| NEU-07 | Spokojna kolorystyka i proste układy | Por. KOL-07, NAW-01 | GOV.UK „Dos and don’ts – autism” | Ocena |
| NEU-08 | Testy z udziałem osób neuroatypowych | Uwzględnienie ich w badaniach użyteczności | Prezentacja „User Feedback Integration” | Plan badań |

**Źródła:** WCAG 2.2; prezentacja z zajęć „Autyzm i zaburzenia sensoryczne – Projektowanie integracyjne”; GOV.UK Accessibility posters; MDN `prefers-reduced-motion` (https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion).
