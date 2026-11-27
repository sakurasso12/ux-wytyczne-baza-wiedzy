# 11. Wydajność (szybkość to też UX)

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| WYD-01 | Largest Contentful Paint | **≤ 2,5 s** (75. percentyl wizyt) | web.dev Core Web Vitals | PageSpeed Insights / Lighthouse |
| WYD-02 | Interaction to Next Paint | **≤ 200 ms** | web.dev Core Web Vitals (INP zastąpił FID w marcu 2024) | jw. |
| WYD-03 | Cumulative Layout Shift | **≤ 0,1** | web.dev Core Web Vitals | jw. |
| WYD-04 | Mało zewnętrznych zależności | Biblioteki z CDN tylko gdy potrzebne; własne pliki zminifikowane | web.dev „Fast load times” | Zakładka Network |
| WYD-05 | Czas ładowania na mobile | 53% wizyt mobilnych jest porzucanych, gdy strona ładuje się > 3 s | Google / SOASTA Research (2016), „The need for mobile speed” | Throttling „Slow 4G” w DevTools |

**Źródła:** web.dev (https://web.dev/articles/vitals); Google „Find out how you stack up to new industry benchmarks for mobile page speed” (2017).
