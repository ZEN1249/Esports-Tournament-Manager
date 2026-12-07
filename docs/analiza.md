# Analiza projektu

## Cel projektu

Aplikacja wspiera organizację drużynowych turniejów e-sportowych. Organizator tworzy turniej, kapitanowie zgłaszają drużyny, a system generuje drabinkę po zakończeniu zapisów. Na podstawie zatwierdzonych wyników system aktualizuje drabinkę aż do wyłonienia zwycięzcy.

## Role użytkowników

| Rola | Uprawnienia |
| --- | --- |
| Gość | Przegląda listę turniejów, szczegóły publicznych wydarzeń, drabinkę i wyniki. |
| Gracz | Zarządza swoim profilem, może należeć do drużyny i korzystać z czatu turnieju, w którym bierze udział. |
| Kapitan | Zarządza składem swojej drużyny i zgłasza ją do turnieju. |
| Organizator | Zarządza utworzonym przez siebie turniejem, otwiera i zamyka zapisy, uruchamia generowanie drabinki oraz wpisuje wyniki. |

Kapitan to funkcja gracza w danej drużynie. Użytkownik, który zakłada turniej, staje się organizatorem tego turnieju.

## Wymagania funkcjonalne

| ID | Wymaganie |
| --- | --- |
| WF-01 | Użytkownik może utworzyć konto i zalogować się. |
| WF-02 | Gracz może utworzyć drużynę, zostać jej kapitanem i dodać graczy do składu. |
| WF-03 | Organizator może utworzyć turniej, podając nazwę, grę, termin rozpoczęcia, wielkość składu i limit drużyn. Może również otworzyć i zamknąć zapisy. |
| WF-04 | Kapitan może zgłosić własną drużynę w trakcie zapisów. System sprawdza wielkość składu, liczbę wolnych miejsc i unikalność zgłoszenia. |
| WF-05 | Po zamknięciu zapisów organizator może uruchomić automatyczne tworzenie drabinki. System tworzy drabinkę pojedynczej eliminacji dla co najmniej dwóch drużyn i przewiduje wolne losy przy niepełnej pierwszej rundzie. |
| WF-06 | Organizator wpisuje wynik gotowego do rozegrania meczu. System zapisuje wynik i przekazuje zwycięzcę do następnego meczu, a po finale oznacza turniej jako zakończony. |
| WF-07 | Użytkownik może przeglądać publiczną listę turniejów, szczegóły turnieju, drabinkę i wyniki. |
| WF-08 | Organizator może uzupełnić szczegółowe statystyki rozegranego meczu. Uczestnicy i organizator mogą czytać oraz wysyłać wiadomości na czacie turnieju. |

## Wymagania niefunkcjonalne

- **Responsywność** — listę turniejów, formularze i drabinkę da się obsłużyć na telefonie i komputerze. Na wąskim ekranie rundy drabinki można przewijać w jej obrębie.
- **Czytelność** — pola formularzy mają etykiety, komunikat wskazuje błędne pole i wyjaśnia problem, a status zapisów oraz wynik są widoczne w tekście.
- **Uprawnienia** — operacje na składzie, zgłoszeniach i wynikach są sprawdzane po stronie serwera. Publiczne widoki pokazują pseudonimy i nazwy drużyn, a dane logowania mają dostęp ograniczony do obsługi konta.
- **Spójność danych** — zapis wyniku i uzupełnienie miejsca zwycięzcy w następnej rundzie są jedną transakcją PostgreSQL. Ponowienie operacji generowania drabinki dla tego samego turnieju zachowuje jedną drabinkę.

## Przykładowy przebieg turnieju

1. Organizator tworzy turniej i otwiera zapisy.
2. Kapitanowie zgłaszają drużyny. Po zamknięciu zapisów organizator uruchamia generowanie drabinki.
3. System tworzy rundy i pary. Drużyna z wolnym losem automatycznie przechodzi dalej bez wyniku punktowego.
4. Organizator wpisuje wyniki rozegranych meczów. Po zapisaniu wyniku finału system oznacza turniej jako zakończony, a drabinka pokazuje zwycięską drużynę.

## Przechowywanie danych

[ERD PostgreSQL](erd.md) obejmuje graczy, drużyny, turnieje, zgłoszenia, drabinkę i oficjalne wyniki. MongoDB będzie przechowywać szczegółowe statystyki meczów oraz wiadomości z czatu turnieju.
