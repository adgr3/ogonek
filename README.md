# Ogonek

**Ogonek** to rodzina małych, otwartych modeli językowych do polszczyzny urzędowej: ogłoszeń przetargowych, konkursów grantowych dla organizacji pozarządowych i dokumentów samorządów.

Nazwa pochodzi od ogonka, czyli znaku diakrytycznego w literach ą i ę. To mała rzecz, bez której polszczyzna nie jest polszczyzną.

Strona modelu na Hugging Face: https://huggingface.co/adegier/Ogonek-150M

## Status: w budowie

- **Ogonek-150M**: model trenowany od zera na publicznych polskich tekstach urzędowych, z własnym polskim tokenizerem. Wersja próbna jest wytrenowana i przechodzi testy. Wagi nie są jeszcze opublikowane.
- **Większy model na bazie Slayer 1B** (SlayerLab): doszkolony do wyciągania danych z ogłoszeń przetargowych, z odpowiedzią „NIE WIEM”, gdy informacji w dokumencie nie ma.
- **Planowana premiera: styczeń 2027.** Wagi, karta modelu z uczciwymi wynikami i porównaniem z innymi polskimi modelami oraz wersje GGUF do uruchomienia na własnym komputerze.

## Co ma umieć

- wyciągać najważniejsze dane z ogłoszeń: zamawiający, przedmiot, wartość, terminy, wadium;
- mówić „NIE WIEM”, zamiast zgadywać;
- działać lokalnie, bez wysyłania dokumentów do zewnętrznych usług.

## Zasady

- tylko publiczne dokumenty, bez danych osobowych;
- licencja: Apache-2.0;
- wyniki testów publikujemy razem z kodem, który pozwala je powtórzyć.

---

**English:** Ogonek is a family of small open language models for Polish administrative text (public procurement notices, NGO grant calls, local government documents). Work in progress; first release planned for January 2027.
