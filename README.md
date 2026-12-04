# inq-hub
Inq-Hub - System zarzadzania wycenami firmy sprzedażowej.

## Zespół
Nazwa: Hanka&Kartony 

Skład:  

1. PM/Backend: Paulina Piotrowska 95505  

2. Frontend: Olena Hakman 78207 

3. DBA/DevOps: Kornel Kopa 95162 

## Stack

| Warstwa | Technologie |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React,  TypeScript, Tailwind CSS |
| DBA | PostgreSQL - Azure Database for PostgreSQL / MySQL  |

## Deploy

### Baza danych w chmurze

Backend łączy się z bazą jako `inqhub_app`, który może tylko odczytywać i zmieniać dane, bez zmian w strukturze tabel. Połączenie jest szyfrowane (`sslmode=require`). Pełne uprawnienia ma tylko administrator serwera.

Nowa baza wymaga dwóch kroków, oba w kontenerze backendu (baza nie jest dostępna spoza sieci):

1. Tabele i dane startowe, z adresem konta administratora:

   ```bash
   az containerapp exec --name ca-inqhub-backend --resource-group rg-wsb-projekt \
     --command "env DATABASE_URL=<adres z kontem administratora> ADMIN_PASSWORD=<hasło> SALES_PASSWORD=<hasło> python -m app.scripts.init_db"
   ```

2. Użytkownik `inqhub_app`: polecenia z `backend/db/app_user.sql` z własnym, losowym hasłem zamiast `demo123`, wykonane kontem administratora. Hasło trafia do `database_url` w `terraform.tfvars`.


## Uruchomienie lokalne

```bash
git clone https://github.com/Chopparini/inq-hub.git
cd inq-hub
```

### Wymagania
- Python 3.12+
- PostgreSQL 16 (lokalnie w Dockerze)
- [Node.js](https://nodejs.org/) 20+ (razem z npm)
> Na Linux/WSL najprościej zainstalować Node przez [nvm](https://github.com/nvm-sh/nvm): `nvm install --lts`

### Baza danych (Docker)

Z głównego katalogu repo:

```bash
cp .env.example .env   # uzupełnij POSTGRES_DB (inqhub), POSTGRES_USER, POSTGRES_PASSWORD
docker compose up -d
```

Plik `.env` jest w `.gitignore` – nie commituj go.
Przy pierwszym starcie Postgres sam wykonuje `backend/db/schema.sql`, `test_data.sql` (konta), `seed.sql` (klienci, produkty, wyceny) i `app_user.sql` (użytkownik bazy dla backendu).

```bash
docker compose down      # zatrzymanie, dane zostają
docker compose down -v   # zatrzymanie i usunięcie danych (przy zmianie schematu)
```

Konta testowe z `test_data.sql`:

| Login | Hasło | Rola |
|---|---|---|
| `admin` | `demo123` | admin |
| `handlowy` | `demo123` | sales |

Backend łączy się z bazą jako `inqhub_app` (hasło `demo123`), który może tylko odczytywać i zmieniać dane, bez zmian w strukturze tabel. Konto z `POSTGRES_USER` jest właścicielem bazy.


### Backend

Wymaga działającej lokalnie bazy danych.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # uzupełnij SECRET_KEY, DATABASE_URL jest gotowy dla lokalnej bazy
uvicorn app.main:app --reload --port 8000
```

`SECRET_KEY` wygenerujesz poleceniem:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

API: http://localhost:8000/api, Swagger: http://localhost:8000/docs

### Backend w Dockerze

```bash
cd backend
docker build -t inq-hub-backend .
docker run --rm -p 8000:8000 \
  -e "DATABASE_URL=postgresql+psycopg://USER:HASLO@host.docker.internal:5432/inqhub" \
  -e "SECRET_KEY=TWOJ_KLUCZ" \
  inq-hub-backend
```

### Frontend

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Aplikacja: http://localhost:5173

### Frontend w Dockerze

```bash
cd frontend
docker build -t inq-hub-frontend --build-arg VITE_API_BASE_URL=http://localhost:8000/api .
docker run -d -p 8080:80 --name inq-hub-frontend inq-hub-frontend
```

Aplikacja: http://localhost:8080

Zatrzymanie i usunięcie kontenera:
```bash
docker stop inq-hub-frontend && docker rm inq-hub-frontend
```



## Funkcjonalności

- Rejestracja i logowanie
- Zapis i przeglądanie wycen/ofert 

## API

- Swagger (testowanie): http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI, np. do importu w Postmanie: http://localhost:8000/openapi.json

| Metoda | Ścieżka | Opis | Statusy |
|---|---|---|---|
| POST | `/auth/register` | rejestracja, nowe konto ma rolę `sales` | 201, 400, 500 |
| POST | `/auth/login` | logowanie (formularz `username`, `password`), zwraca token | 200, 400, 401, 500 |
| GET | `/auth/me` | dane zalogowanego użytkownika, wymaga tokenu | 200, 401, 500 |
| GET | `/health` | stan serwera i połączenia z bazą | 200, 503 |
| GET | `/version` | identyfikator commita wdrożonej wersji | 200 |
| GET | `/quotes` | lista wycen z klientem i sumą | 200, 500 |
| GET | `/quotes/{id}` | szczegóły wyceny z pozycjami | 200, 400, 404, 500 |
| POST | `/quotes` | utworzenie wyceny, numer nadaje serwer | 201, 400, 500 |
| PUT | `/quotes/{id}` | zastąpienie nagłówka i pozycji wyceny | 200, 400, 404, 500 |
| DELETE | `/quotes/{id}` | usunięcie wyceny z pozycjami | 204, 400, 404, 500 |
| GET | `/clients` | lista klientów z pełnymi danymi | 200, 500 |
| GET | `/clients/{id}` | szczegóły klienta | 200, 400, 404, 500 |
| POST | `/clients` | dodanie klienta, tylko admin | 201, 400, 401, 403, 500 |
| PUT | `/clients/{id}` | edycja klienta, tylko admin | 200, 400, 401, 403, 404, 500 |
| DELETE | `/clients/{id}` | usunięcie klienta bez wycen, tylko admin | 204, 400, 401, 403, 404, 500 |
| GET | `/products` | lista aktywnych produktów do formularza | 200, 500 |


### Autoryzacja

Endpointy wymagające logowania przyjmują token w nagłówku `Authorization: Bearer <token>`.
W Swaggerze kliknij **Authorize** i podaj login i hasło, a token zostanie dodany do zapytań sam.
Brak tokenu daje 401, a zalogowanie bez wymaganej roli daje 403.


### Postman

```bash
curl -X POST http://localhost:8000/api/quotes \
  -H "Content-Type: application/json" \
  -d '{"clientId": 2, "items": [{"productId": 1, "quantity": 500}]}'
```

## Struktura projektu

```
inq-hub/
├── backend/
│   ├── app/
│   │   ├── core/                  # konfiguracja, połączenie z bazą, obsługa błędów
│   │   ├── models/                # modele bazy danych
│   │   ├── routers/               # endpointy API
│   │   ├── schemas/               # walidacja danych
│   │   ├── services/              # logika biznesowa
│   │   └── main.py                # aplikacja FastAPI
│   ├── tests/
│   └── requirements.txt
├── docs/
│   ├── database/                  # schemat bazy i dane testowe
│   └── mockups/                   # makiety stron
├── frontend/
│   └── src/
│       ├── api/                   # komunikacja z backendem
│       ├── components/            # komponenty wielokrotnego użytku
│       ├── pages/                 # widoki/strony
│       └── types/                 # typy danych
├── shared/
├── terraform/                     # infrastruktura Azure
├── docker-compose.yml             # lokalna baza danych
└── README.md
```

## Bezpieczeństwo

### Reguły ruchu

| Warstwa | Kierunek | Źródło / cel | Port | Akcja | Uzasadnienie |
|---|---|---|---|---|---|
| Web (frontend) | Inbound | Internet | 443 | Allow | jedyny publiczny punkt wejścia |
| | Inbound | Internet | 80 | przekierowanie | HTTP przekierowany na HTTPS |
| | Outbound | backend | 80 → 8000 | Allow | nginx przekazuje `/api` do backendu wewnątrz środowiska |
| App (backend) | Inbound | frontend (środowisko Container Apps) | 8000 | Allow | ingress wewnętrzny |
| | Inbound | VirtualNetwork | 10250, 30000–32767 | Allow | ruch infrastruktury Container Apps |
| | Inbound | VirtualNetwork | dowolny | Deny | pozostały ruch z sieci |
| | Outbound | `snet-db` | 5432 | Allow | połączenie z bazą, TLS 1.2 |
| DB (PostgreSQL) | Inbound | `snet-app` (10.0.2.0/24) | 5432 | Allow | tylko backend |
| | Inbound | VirtualNetwork | dowolny | Deny | pozostałe podsieci |
| | Inbound | Internet | dowolny | Deny | brak publicznego dostępu |
| | Outbound | – | – | domyślne Azure | baza nie inicjuje połączeń |


### Weryfikacja

| Test | Jak sprawdzić | Oczekiwany wynik |
|---|---|---|
| Baza niedostępna z internetu | `Test-NetConnection psql-inqhub.postgres.database.azure.com -Port 5432` | brak połączenia albo brak nazwy w DNS |
| Backend niedostępny z internetu | publiczny adres backendu z `/api/health` | brak odpowiedzi API |
| Przekierowanie na HTTPS | `curl -I http://<adres frontendu>` | kod przekierowania i `Location: https://...` |
| Nagłówki bezpieczeństwa | DevTools → Network → Response Headers | `strict-transport-security`, `x-content-type-options`, `x-frame-options`, `referrer-policy` |
| Zapis danych | dodanie wyceny w aplikacji i odświeżenie strony | wycena widoczna na liście |

## Architektura

```mermaid
%%{init: {"flowchart": {"subGraphTitleMargin": {"top": 5, "bottom": 25}}}}%%
flowchart LR
    U["Użytkownik"]
    subgraph VNET["vnet-projekt 10.0.0.0/16 – Azure"]
        subgraph APP["snet-app 10.0.2.0/24 – Container Apps cae-inqhub"]
            FE["Presentation<br/>ca-inqhub-frontend<br/>nginx + React"]
            BE["Application<br/>ca-inqhub-backend<br/>FastAPI"]
        end
        subgraph DBNET["snet-db 10.0.3.0/24 – prywatna"]
            DB[("Data<br/>psql-inqhub<br/>PostgreSQL 16")]
        end
    end
    LOG["Log Analytics<br/>log-inqhub"]

    U -- "HTTPS 443" --> FE
    FE -- "/api, port 8000<br/>tylko wewnątrz środowiska" --> BE
    BE -- "port 5432, TLS" --> DB
    BE -. "logi" .-> LOG
    DB -. "logi" .-> LOG
```

| Warstwa | Zasoby | Dostęp |
|---|---|---|
| Web | `ca-inqhub-frontend` – nginx serwuje React i przekazuje `/api` do backendu | jedyny publiczny punkt wejścia, tylko HTTPS |
| App | `ca-inqhub-backend` – FastAPI | ingress wewnętrzny, niedostępny z internetu |
| Dane | `psql-inqhub` – PostgreSQL 16 Flexible Server | prywatna podsieć, `nsg-db` wpuszcza 5432 tylko z `snet-app` |
| Logi | `log-inqhub` – logi kontenerów i bazy | portal Azure, zapytania KQL |
| CI/CD | GitHub Actions → GHCR → Container Apps | logowanie do Azure przez OIDC, bez haseł w repo |

## Branche

- `main` – stabilna wersja
- `development` – bieżąca praca, tu trafiają zmiany przed mergem do `main`


## Testy

| Rodzaj | Gdzie | Uruchomienie |
|---|---|---|
| jednostkowe | `backend/tests` | `cd backend && pytest -v` |
| API | `backend/tests/test_live_api.py` | `LIVE_APP_URL=http://localhost:8000 pytest tests/test_live_api.py -v` |
| E2E | `e2e/tests` | `cd e2e && npm ci && npx playwright install --with-deps chromium && npx playwright test` |

Testy API i E2E wymagają działającej aplikacji. Adres podaje `LIVE_APP_URL` (dla E2E domyślnie `http://localhost:5173`), konto `LIVE_USER` i `LIVE_PASSWORD` (domyślnie konto testowe z lokalnej bazy). Bez `LIVE_APP_URL` testy API są pomijane. Na systemach nieobsługiwanych przez Playwright testy E2E można uruchomić w obrazie `mcr.microsoft.com/playwright`.

### Wyniki w CI

Testy jednostkowe idą przy każdym pushu i PR. Po wdrożeniu na `main` job `e2e-tests` uruchamia testy API i E2E na produkcji. Raporty są w przebiegu w Actions → **Artifacts** → `raporty-testow`:

- `backend/test-results/api.xml` – wynik testów API (JUnit)
- `e2e/playwright-report/index.html` – raport HTML Playwrighta
- `e2e/test-results/` – przy błędzie screenshot, wideo i trace (`npx playwright show-trace <plik>`)

Czerwony `e2e-tests` przy zielonym `healthcheck` oznacza, że aplikacja działa, ale któraś ścieżka zwraca zły wynik. Zacznij od raportu HTML.


## Monitoring i koszty

| Obszar | Konfiguracja |
|---|---|
| Budżet | Azure Cost Management, 5 USD/mies., alerty e-mail do zespołu przy 50%, 80% i 100% |
| Health check | `GET /api/health`: 200 `UP` albo 503 `DOWN` bez bazy; sonda readiness backendu i sprawdzenie po wdrożeniu |
| Sondy liveness | backend `/api/version` (niezależna od bazy), frontend `/` |
| Logi | Log Analytics `log-inqhub`, retencja 30 dni, limit 0,5 GB/dzień; backend w `ContainerAppConsoleLogs_CL`, baza w `AzureDiagnostics`; poziom: `LOG_LEVEL` |
| Dashboard | `inq-hub monitoring` w `rg-wsb-projekt`: żądania wg kodów, czas odpowiedzi, CPU i pamięć, metryki bazy |

Zdarzenia backendu w Log Analytics:

```kusto
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == "ca-inqhub-backend"
| where Log_s has_any ("WARNING", "ERROR")
| order by TimeGenerated desc
```
