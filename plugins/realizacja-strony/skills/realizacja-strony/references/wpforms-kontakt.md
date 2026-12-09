# Formularz (WPForms) i sekcja kontaktowa

Wg lekcji BNS o zakładce Kontakt. Formularz ZAWSZE w WPForms, nigdy widżetem „Formularz” Elementora.

## Formularz w WPForms
1. WPForms → Dodaj nowy → nazwa „Formularz kontaktowy” → Utwórz pusty formularz (bez generatora AI, bez kreatora).
2. Pola: Imię i nazwisko, E-mail, Telefon, Akapit tekstu („Twoja wiadomość”) + pola z projektu (np. plik ze zdjęciem).
   Jeśli formularz wychodzi za wysoki: pole „Układ” z dwiema kolumnami → E-mail i Telefon w jednym wierszu.
3. Ustawienia → Ogólne: tekst przycisku z projektu (domyślnie „Wyślij”).
4. Ustawienia → Powiadomienia:
   - adres e-mail odbiorcy: adres klienta, na który mają przychodzić zapytania (zapytaj użytkownika, jeśli go nie znasz);
   - temat: „Nowy formularz – {imię i nazwisko}” (tag dynamiczny pola);
   - nazwa nadawcy: tag „Imię i nazwisko”; e-mail nadawcy: adres W DOMENIE strony (np. kontakt@domena-klienta.pl) —
     inaczej wiadomości mogą nie dochodzić; „Odpowiedz do”: tag pola E-mail;
   - treść: {all_fields}.
5. Ustawienia → Potwierdzenia: komunikat z projektu albo domyślny „Dziękujemy za kontakt. Wkrótce się odezwiemy.”
6. Zapisz. Jeśli brakuje wersji Pro wtyczki — poproś użytkownika o wgranie pliku WPForms Pro (Wtyczki → Dodaj wtyczkę →
   Wyślij wtyczkę na serwer). O licencjach nie wspominasz i niczego w tej sprawie nie proponujesz.

## Wstawienie i wygląd (Elementor)
- Widżet WPForms → wybierz „Formularz kontaktowy”; **tytuł formularza wyłączony**.
- Styl: wyrównanie domyślne; tło formularza przezroczyste; szerokość domyślna.
- Etykiety: czcionka nagłówków, grubość 600, kolor tekstu.
- Pola: jasne tło (np. #F8F8F8 lub drugi ton bazy), bez obramowania, zaokrąglenie takie jak w reszcie strony,
  dopełnienie ok. 20 px z lewej.
- Przycisk: tło w kolorze akcentu, biały tekst, zaokrąglenie jak inne przyciski, **pełna szerokość**.

## Sekcja / zakładka Kontakt
- Układ lewo–prawo: po lewej nagłówek, krótki opis, lista ikon (telefon, e-mail, adres — tekst wyraźnie pogrubiony,
  to po to użytkownik tu przychodzi), godziny otwarcia, ikony społecznościowe; po prawej formularz.
- Ikony społecznościowe: kolory własne (tło akcent, ikona biała), rozmiar ok. 18 px, podlinkowane do profili klienta.
- Pod spodem mapa Google: adres firmy, powiększenie 12–14, wysokość 350–400 px; opcjonalnie nasycenie 0
  i kolor po najechaniu (przejście 0,5 s).
- Gotową sekcję kontaktową skopiuj na dół strony głównej i innych podstron, gdzie ma być.

## Test (obowiązkowy)
Otwórz stronę (nie edytor), wypełnij formularz, wyślij. Sprawdź komunikat potwierdzenia. Poproś użytkownika, żeby
sprawdził skrzynkę — pierwsza wiadomość często trafia do spamu („To nie jest spam”).
