# Dokument wymagań produktu (PRD) - 10x-cards

## 1. Przegląd produktu

10x-cards to prosta webowa aplikacja do szybkiego tworzenia i zarządzania fiszkami edukacyjnymi. Kluczową funkcjonalnością jest generowanie kandydatów na fiszki za pomocą AI na podstawie wklejonego tekstu (1000–10000 znaków) oraz możliwość manualnego tworzenia fiszek. Aplikacja zapewnia spójną walidację danych na wszystkich warstwach, prosty system kont użytkowników z uwierzytelnianiem email/hasło i integrację z istniejącym algorytmem powtórek.

## 2. Problem użytkownika

Manualne tworzenie wysokiej jakości fiszek jest czasochłonne i zniechęca do korzystania z metody spaced repetition. Użytkownik potrzebuje szybkiego sposobu na generowanie i edycję fiszek, aby skupić się na nauce, a nie na przygotowywaniu materiałów.

## 3. Wymagania funkcjonalne

- Generowanie kandydatów na fiszki przez AI na podstawie wklejonego tekstu (1000–10000 znaków)
- Manualne tworzenie fiszek przez formularz (pole przód do 200 znaków, pole tył do 500 znaków)
- Spójna walidacja ograniczeń długości pól i niepustych treści na frontendzie, backendzie i w bazie danych
- Widok recenzji AI-kandydatów z możliwością inline edycji oraz akcjami: zaakceptuj, edytuj, odrzuć
- Przechowywanie zaakceptowanych fiszek w bazie danych
- Rejestracja, logowanie (email/hasło)
- Integracja z istniejącym algorytmem powtórek (bez tworzenia nowego zaawansowanego algorytmu)
- Logowanie zdarzeń generowania fiszek w dedykowanych tabelach w bazie

## 4. Granice produktu

W zakres MVP wchodzi:

- Generowanie fiszek przez AI z tekstu kopiuj-wklej
- Manualne tworzenie, edycja, usuwanie i przegląd fiszek
- System kont użytkowników z uwierzytelnianiem email/hasło i weryfikacją
- Integracja z gotowym algorytmem powtórek
- Logowanie zdarzeń generowania w bazie

Poza zakresem MVP (do późniejszej rozbudowy):

- Własny zaawansowany algorytm powtórek
- Import formatów (PDF, DOCX)
- Współdzielenie zestawów między użytkownikami
- Integracje z platformami edukacyjnymi
- Aplikacje mobilne
- Filtrowanie i sortowanie listy fiszek

## 5. Historyjki użytkowników

US-001  
Tytuł: Rejestracja konta z weryfikacją email  
Opis: Nowy użytkownik zakłada konto, podając email i hasło. Po rejestracji otrzymuje email z tokenem weryfikacyjnym. Konto pozostaje nieaktywne do potwierdzenia.  
Kryteria akceptacji:  
- Użytkownik wypełnia formularz email i hasło (min. 8 znaków)  
- Email jest sprawdzany pod kątem unikalności i poprawnego formatu  
- Hasło jest hashowane (BCrypt, cost >= 10)  
- Wysyłany jest link weryfikacyjny z tokenem ważnym przez X godzin  
- Konto aktywuje się po kliknięciu w link  
- W bazie zapisywane jest zdarzenie rejestracji i weryfikacji w tabeli logów auth

US-002  
Tytuł: Logowanie do aplikacji  
Opis: Zweryfikowany użytkownik loguje się przy użyciu email i hasła.  
Kryteria akceptacji:  
- Użytkownik podaje poprawny email i hasło  
- System zwraca sesję JWT lub ciasteczko sesyjne z bezpiecznymi ustawieniami  
- Przy 5 nieudanych próbach konto zostaje blokowane na X minut  
- W tabeli logów auth zapisywane jest zdarzenie logowania i ewentualnej blokady

US-003  
Tytuł: Resetowanie hasła  
Opis: Użytkownik może poprosić o reset hasła, otrzymuje email z jednorazowym tokenem. Po kliknięciu i podaniu nowego hasła resetuje hasło.  
Kryteria akceptacji:  
- Generowany jest jednorazowy token resetujący ważny przez X godzin  
- Token jest unikalny i przechowywany w bazie z timestampem  
- Użytkownik ustawia nowe hasło (min. 8 znaków)  
- Logowane są zdarzenia generowania i wykorzystania tokena reset

US-004  
Tytuł: Generowanie fiszek przez AI  
Opis: Użytkownik wkleja blok tekstu (1000–10000 znaków) i wysyła żądanie generowania.  
Kryteria akceptacji:  
- Tekst wejściowy jest walidowany pod kątem długości i niepustej zawartości  
- Aplikacja wywołuje zewnętrzne API AI i otrzymuje listę kandydatów  
- W bazie logów generowania zapisywane są user_id, długość wejścia, timestamp i liczba kandydatów

US-005  
Tytuł: Recenzja i akceptacja kandydatów AI  
Opis: Użytkownik przegląda listę kandydatów na fiszki, może inline edytować treść, zaakceptować lub odrzucić każdy element.  
Kryteria akceptacji:  
- Kandydaci są prezentowani w kolejności otrzymanej od AI  
- Dla każdego kandydata dostępne są przyciski zaakceptuj, edytuj, odrzuć  
- Inline edycja honoruje limity  (przód ≤ 200, tył ≤ 500 znaków)  
- Zaakceptowane fiszki zapisywane są w bazie, odrzucone nie są przechowywane  
- Zdarzenia akceptacji/odrzucenia są logowane z odniesieniem do card_id jeśli zaakceptowane

US-006  
Tytuł: Manualne tworzenie fiszki  
Opis: Z poziomu listy fiszek użytkownik klika przycisk Nowa fiszka, wypełnia pola i zapisuje.  
Kryteria akceptacji:  
- Formularz zawiera pola przód (do 200 znaków) i tył (do 500 znaków)  
- Walidacja długości i niepustej treści po stronie frontu i backendu  
- Nowa fiszka pojawia się na liście zapisanych fiszek po zatwierdzeniu

US-007  
Tytuł: Przegląd i wyszukiwanie zapisanych fiszek  
Opis: Użytkownik wyświetla listę swoich zapisanych fiszek. (Brak filtrowania i paginacji w MVP)  
Kryteria akceptacji:  
- Lista zawiera wszystkie fiszki danego użytkownika  
- Każda pozycja pokazuje przód oraz przyciski edycji i usunięcia  
- Niezalogowany użytkownik nie ma dostępu do listy

US-008  
Tytuł: Edycja zapisanej fiszki  
Opis: Użytkownik może edytować wcześniej zapisane fiszki, zmieniając treść przód/tył.  
Kryteria akceptacji:  
- Użytkownik klika Edytuj, wprowadza zmiany inline lub w formularzu  
- Ponowna walidacja limitów długości  
- Zmiany są zapisywane w bazie i odzwierciedlane na liście

US-009  
Tytuł: Usunięcie zapisanej fiszki  
Opis: Użytkownik może usunąć wybraną fiszkę, potwierdzając operację.  
Kryteria akceptacji:  
- Pokazywane jest okno potwierdzenia przed usunięciem  
- Po potwierdzeniu fiszka jest usuwana z bazy i listy  
- Operacja jest logowana w systemie

US-010  
Tytuł: Wylogowanie i ochrona zasobów  
Opis: Użytkownik może się wylogować, a dostęp do funkcji aplikacji wymaga aktywnej sesji.  
Kryteria akceptacji:  
- Po wylogowaniu token sesyjny jest unieważniany  
- Próba dostępu do chronionych zasobów przekierowuje do strony logowania

## 6. Metryki sukcesu
1. Efektywność generowania fiszek:
    - 75% wygenerowanych przez AI fiszek jest akceptowanych przez użytkownika.
    - Użytkownicy tworzą co najmniej 75% fiszek z wykorzystaniem AI (w stosunku do wszystkich nowo dodanych fiszek).
3. Zaangażowanie:
    - Monitorowanie liczby wygenerowanych fiszek i porównanie z liczbą zatwierdzonych do analizy jakości i użyteczności.
