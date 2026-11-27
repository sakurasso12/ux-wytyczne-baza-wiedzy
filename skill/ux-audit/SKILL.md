---
name: ux-audit
description: Audyt UX i dostępności strony internetowej według bazy wiedzy z tego repozytorium. Użyj, gdy użytkownik prosi o sprawdzenie strony pod kątem UX, WCAG, czytelności, responsywności albo projektowania dla osób neuroatypowych, lub o raport z listą błędów i wagami.
---

# UX audit – jedna komenda, cały audyt

Wykonujesz audyt strony (URL albo lokalne pliki HTML/CSS/JS) według `CHECKLIST.md` i wytycznych z katalogu `wytyczne/` tego repozytorium.

## Wejście
- Adres strony lub ścieżka do plików. Opcjonalnie: opis persony i jej celu.

## Kroki
1. **Persona i ścieżka.** Jeśli nie podano persony, zaproponuj jedną (kto, cel, urządzenie, ograniczenia) i zaplanuj ścieżkę, która przechodzi przez wszystkie ekrany/sekcje.
2. **Przejście ścieżki.** Dla każdego kroku zrób zrzut ekranu (desktop 1366 px i telefon 390 px), jeśli masz przeglądarkę; w przeciwnym razie analizuj kod.
3. **Pomiary automatyczne** (jeśli to możliwe):
   - kontrast kluczowych tekstów (wzór WCAG na luminancję względną) – `KOL-01…03`,
   - obrazy bez `alt` – `DOS-01`,
   - `scrollWidth > clientWidth` przy 320–390 px – `RWD-01`,
   - `<html lang>`, `<title>`, struktura nagłówków – `DOS-06…08`,
   - przyciski bez nazwy dostępnej i bez działania – `DOS-05`, `INT-02`,
   - `prefers-reduced-motion`, animacje, autoodtwarzanie – `NEU-02…04`,
   - metryki Lighthouse / Core Web Vitals – `WYD-01…03`.
4. **Checklista.** Przejdź `CHECKLIST.md` punkt po punkcie. Każdy niespełniony punkt zapisz jako błąd.
5. **Wagi.** Nadaj wagę 1–4 według skali z `CHECKLIST.md` (4 = blokuje zadanie albo wyklucza grupę użytkowników).
6. **Poprawki.** Do każdego błędu podaj konkretną poprawkę (fragment CSS/HTML albo opis) i ID wytycznej.

## Wyjście
Raport w Markdown:
1. Persona i ścieżka (kroki z numerami zrzutów).
2. Tabela błędów: `Nr | Krok | Błąd | ID wytycznej | Waga | Dowód | Poprawka`, posortowana malejąco po wadze.
3. Podsumowanie: suma wag na ekran, 3 najważniejsze poprawki na start.

## Zasady
- Nie zgaduj pomiarów – jeśli czegoś nie da się zmierzyć, napisz, jak to sprawdzić.
- Powołuj się wyłącznie na ID z bazy wiedzy; źródła są w `ZRODLA.md`.
- Nie publikuj danych osobowych ze strony (telefon, e-mail) w zrzutach – zamaskuj je.
