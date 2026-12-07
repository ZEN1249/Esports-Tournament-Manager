#  Hala Sportowa - System Rezerwacji i Informacji

Nowoczesna aplikacja internetowa stworzona dla miejskiej hali sportowej. Umożliwia przeglądanie oferty obiektu, sprawdzanie dostępności boisk i sal w czasie rzeczywistym oraz dokonywanie rezerwacji online przez użytkowników indywidualnych i kluby sportowe.

##  Główne funkcjonalności

* **System rezerwacji online:** Interaktywny kalendarz pozwalający na rezerwację sektorów hali (boisko główne, korty tenisowe, sala fitness, siłownia).
* **Harmonogram zajęć i wydarzeń:** Aktualny grafik zajęć grupowych, treningów klubowych oraz nadchodzących turniejów.
* **Cennik i karnety:** Przejrzysty wykaz cen wynajmu obiektu w zależności od pory dnia oraz możliwość zakupu karnetów online.
* **Panel Użytkownika:** Zarządzanie własnymi rezerwacjami, historia płatności oraz pobieranie faktur.
* **Panel Administratora:** Zarządzanie grafikiem, zatwierdzanie rezerwacji grupowych, dodawanie aktualności oraz generowanie raportów obłożenia.
* **Wirtualny spacer / Galeria:** Prezentacja zaplecza technicznego, szatni oraz nawierzchni sportowych.

##  Technologie

Projekt został zbudowany przy użyciu nowoczesnego stosu technologicznego:

* **Frontend:** React.js / Next.js, TypeScript, Tailwind CSS
* **Backend:** Node.js, Express (lub NestJS)
* **Baza danych:** PostgreSQL (zarządzana przez Prisma ORM)
* **Autoryzacja:** JSON Web Tokens (JWT) / NextAuth.js
* **Płatności:** Integracja z Przelewy24 / Stripe

 ## Struktura projektu

hala-sportowa-app/
├── prisma/             # Schematy i migracje bazy danych
├── public/             # Pliki statyczne (zdjęcia hali, ikony)
├── src/
│   ├── components/     # Komponenty UI (Kalendarz, Nawigacja, Karty ofert)
│   ├── pages/          # Widoki aplikacji i endpointy API
│   ├── services/       # Logika biznesowa (np. obsługa rezerwacji i płatności)
│   ├── styles/         # Style globalne
│   └── utils/          # Funkcje pomocnicze
├── .env.example        # Szablon zmiennych środowiskowych
├── package.json        # Zależności i skrypty projektu
└── README.md           # Dokumentacja projektu


##  Instalacja i uruchomienie lokalne

Aby uruchomić projekt na własnym komputerze, wykonaj poniższe kroki:

### Wymagania wstępne

* Uruchomiony serwer **MongoDB** na `localhost:27017`
* Część 1: rozszerzenie **MongoDB for VS Code** z połączeniem do `mongodb://localhost:27017`
* Część 2: **Node.js 20.19 lub nowszy** (sprawdzenie: `node --version`)


### Krok po kroku

        1. **Sklonuj repozytorium:**
        ```bash
        git clone [https://github.com/twoja-nazwa/hala-sportowa-app.git](https://github.com/twoja-nazwa/hala-sportowa-app.git)
        cd hala-sportowa-app

        2. Zainstaluj zależności:

        Bash
        npm install


            3. Skonfiguruj zmienne środowiskowe:
        Skopiuj plik przykładowy i uzupełnij własnymi danymi (np. dostęp do bazy danych):

        Bash
        cp .env.example .env


            4. Uruchom migracje bazy danych:

        Bash
        npx prisma migrate dev


            5. Uruchom serwer deweloperski:

        Bash
        npm run dev
