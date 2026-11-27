# 06. Formularze

| ID | Wytyczna | Dokładne wymaganie | Kryterium / źródło | Jak sprawdzić |
|---|---|---|---|---|
| FOR-01 | Widoczne etykiety nad polami | `<label for>` zawsze widoczny; placeholder nie zastępuje etykiety | WCAG 3.3.2 Labels or Instructions (A); NN/g „Placeholders in Form Fields Are Harmful” (2014) | Kod / ocena |
| FOR-02 | Jedna kolumna | Pola jedno pod drugim | Baymard Institute; CXL „Form field usability” | Ocena |
| FOR-03 | Walidacja w trakcie (inline) | Komunikat przy polu po jego opuszczeniu; badanie: +22% skuteczności, −42% czasu wypełniania | L. Wroblewski, „Inline Validation in Web Forms”, A List Apart (2009) | Test formularza |
| FOR-04 | Konkretne komunikaty błędów | Co jest źle i jak to poprawić, przy polu, tekstem (nie tylko kolorem) | WCAG 3.3.1 Error Identification (A), 3.3.3 Error Suggestion (AA) | Wyślij pusty formularz |
| FOR-05 | Dane nie znikają po błędzie | Zachowanie wpisanych wartości; nie wymagać ponownego wpisania | WCAG 3.3.7 Redundant Entry (A) | Wywołaj błąd |
| FOR-06 | Autouzupełnianie | Właściwe `autocomplete` (`name`, `email`, `tel`) i `type` pól | WCAG 1.3.5 Identify Input Purpose (AA) | Kod |
| FOR-07 | Bez testów poznawczych przy logowaniu/wysyłce | Bez zagadek matematycznych / trudnych CAPTCHA, albo z alternatywą | WCAG 3.3.8 Accessible Authentication (AA) | Ocena |
| FOR-08 | Opisowy przycisk wysyłki | „Wyślij zgłoszenie”, nie „OK” / „→” | NN/g „OK–Cancel or Cancel–OK?”, GOV.UK „buttons” | Ocena |
| FOR-09 | Potwierdzenie wysłania | Jasna informacja o sukcesie i dalszych krokach, ogłaszana czytnikom | WCAG 4.1.3 Status Messages (AA) | Wyślij formularz |

**Źródła:** WCAG 2.2; NN/g (https://www.nngroup.com/articles/form-design-placeholders/); Baymard (https://baymard.com/blog); A List Apart (https://alistapart.com/article/inline-validation-in-web-forms/); GOV.UK Design System – Buttons.
