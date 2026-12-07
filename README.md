# 🎮 Arena E-Sportowa - System Organizacji Turniejów i Rezerwacji

Nowoczesna aplikacja internetowa stworzona dla organizatorów wydarzeń e-sportowych oraz centrów gamingowych. Umożliwia przeglądanie nadchodzących rozgrywek, sprawdzanie dostępności stanowisk gamingowych i scen turniejowych w czasie rzeczywistym oraz rejestrację drużyn i zakup biletów przez graczy oraz kibiców.

## ✨ Główne funkcjonalności

- **System rejestracji i rezerwacji online:** Interaktywny kalendarz pozwalający na zgłaszanie drużyn do turniejów oraz rezerwację stref (scena główna, strefa PC Bootcamp, strefa konsolowa, pokoje streamerskie).
- **Harmonogram turniejów i wydarzeń:** Aktualny grafik rozgrywek ligowych, kwalifikacji, LAN-party oraz transmisji na żywo.
- **Bilety i pakiety VIP:** Przejrzysty wykaz cen wejściówek dla widzów, wpisowego dla drużyn oraz możliwość zakupu karnetów online.
- **Panel Gracza i Kapitana:** Zarządzanie składem drużyny, historia meczów, statusy zgłoszeń oraz pobieranie faktur.
- **Panel Organizatora (Admina):** Zarządzanie drabinkami turniejowymi, zatwierdzanie zgłoszeń drużyn, dodawanie aktualności oraz generowanie raportów frekwencji.
- **Wirtualny spacer / Galeria:** Prezentacja zaplecza sprzętowego, specyfikacji komputerów, strefy VIP oraz sceny głównej.

## 🛠️ Technologie

Projekt został zbudowany przy użyciu nowoczesnego stosu technologicznego:

- **Frontend:** React.js / Next.js, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express (lub NestJS)
- **Baza danych:** MongoDB (zarządzana przez Prisma ORM / Mongoose)
- **Autoryzacja:** JSON Web Tokens (JWT) / NextAuth.js
- **Płatności:** Integracja z Przelewy24 / Stripe

## 📁 Struktura projektu

```text
esport-organizer-app/
├── prisma/             # Schematy i modele bazy danych
├── public/             # Pliki statyczne (grafiki turniejowe, logo gier, ikony)
├── src/
│   ├── components/     # Komponenty UI (Drabinki, Kalendarz, Nawigacja, Karty turniejów)
│   ├── pages/          # Widoki aplikacji i endpointy API
│   ├── services/       # Logika biznesowa (np. obsługa zapisów, drabinek i płatności)
│   ├── styles/         # Style globalne
│   └── utils/          # Funkcje pomocnicze
├── .env.example        # Szablon zmiennych środowiskowych
├── package.json        # Zależności i skrypty projektu
└── README.md           # Dokumentacja projektu
```

## 🚀 Instalacja i uruchomienie lokalne

Aby uruchomić projekt na własnym komputerze, wykonaj poniższe kroki:

### Wymagania wstępne

- Uruchomiony serwer **MongoDB** na `localhost:27017`
- Część 1: rozszerzenie **MongoDB for VS Code** z połączeniem do `mongodb://localhost:27017`
- Część 2: **Node.js 20.19 lub nowszy** (sprawdzenie: `node --version`)

### Krok po kroku

1. **Sklonuj repozytorium:**
   ```bash
   git clone https://github.com/twoja-nazwa/esport-organizer-app.git
   cd esport-organizer-app
   ```

2. **Zainstaluj zależności:**
   ```bash
   npm install
   ```

3. **Skonfiguruj zmienne środowiskowe:**
   Skopiuj plik przykładowy i uzupełnij własnymi danymi (np. URI połączenia z MongoDB):
   ```bash
   cp .env.example .env
   ```

4. **Zsynchronizuj schemat bazy danych (Prisma + MongoDB):**
   ```bash
   npx prisma db push
   ```

5. **Uruchom serwer deweloperski:**
   ```bash
   npm run dev
   ```

Aplikacja będzie dostępna pod adresem: `http://localhost:3000`
