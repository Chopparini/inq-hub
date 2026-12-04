# inq-hub

[![CI & Security Scan](https://github.com/Chopparini/inq-hub/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chopparini/inq-hub/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Chopparini/inq-hub?include_prereleases)](https://github.com/Chopparini/inq-hub/releases)
[![Live](https://img.shields.io/badge/live-Azure-0078D4)](https://ca-inqhub-frontend.livelybeach-e6086523.swedencentral.azurecontainerapps.io)

**Aplikacja:** https://ca-inqhub-frontend.livelybeach-e6086523.swedencentral.azurecontainerapps.io
(pierwsze wejście po przerwie trwa ok. 30 s – Azure usypia nieużywane zasoby)

## O projekcie

Inq-Hub to system do przygotowywania wycen opakowań kartonowych dla firmy sprzedażowej. Handlowiec wybiera klienta i produkty z katalogu, podaje nakład, a system nadaje numer wyceny, liczy wartość i przechowuje historię ze statusem (wersja robocza, wysłana, zaakceptowana). Zastępuje wyceny prowadzone w arkuszach i mailach jednym miejscem dostępnym z przeglądarki.

## Zespół

Hanka&Kartony

| Osoba | Nr albumu | Rola |
|---|---|---|
| Paulina Piotrowska | 95505 | PM, Backend |
| Olena Hakman | 78207 | Frontend |
| Kornel Kopa | 95162 | DBA, DevOps |

## Stack

| Warstwa | Technologie |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, nginx |
| Backend | Python 3.12, FastAPI, SQLAlchemy, Pydantic, JWT |
| Baza danych | PostgreSQL 16 – Azure Database for PostgreSQL Flexible Server, lokalnie Docker |
| Chmura | Azure Container Apps, VNet z prywatnymi podsieciami, Log Analytics |
| IaC i CI/CD | Terraform, GitHub Actions, GitHub Container Registry |
| Testy | pytest, httpx, Playwright |

## Deploy

### Wdrożenie (CI/CD)

Każdy push i PR do `development`, `main` i `release/**` uruchamia CI: skan sekretów i podatności, testy backendu oraz build obrazów i frontendu. Push na `main` dodatkowo wdraża aplikację:

1. obrazy backendu i frontendu trafiają do GHCR z tagiem commita,
2. `az containerapp update` podmienia obrazy w Container Apps (logowanie do Azure przez OIDC),
3. healthcheck sprawdza `/api/health` i czy `/api/version` zgadza się z commitem,
4. testy API i E2E na produkcji.

Infrastrukturę opisuje Terraform w `terraform/` (stan w Azure Storage). Obrazy kontenerów podmienia pipeline, nie Terraform.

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

Baza działa zawsze w Dockerze. Backend i frontend można uruchomić lokalnie albo w kontenerach.

### Wymagania

- [Docker](https://docs.docker.com/get-docker/) z Docker Compose
- do uruchomienia lokalnie: Python 3.12+ i [Node.js](https://nodejs.org/) 20+ (na Linux/WSL najprościej przez [nvm](https://github.com/nvm-sh/nvm): `nvm install --lts`)

### 1. Pobranie repo i konfiguracja

```bash
git clone https://github.com/Chopparini/inq-hub.git
cd inq-hub
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

| Plik | Do czego | Co uzupełnić |
|---|---|---|
| `.env` | baza w Dockerze | `POSTGRES_DB=inqhub`, `POSTGRES_USER`, `POSTGRES_PASSWORD` – dowolne wartości |
| `backend/.env` | backend | `SECRET_KEY` – wygeneruj poleceniem niżej, `DATABASE_URL` jest gotowy |
| `frontend/.env` | frontend lokalnie (nie w kontenerze) | nic |

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

Pliki `.env` są w `.gitignore` – nie commituj ich.

### 2. Baza danych

```bash
docker compose up -d
```

Przy pierwszym starcie Postgres sam wykonuje `backend/db/schema.sql`, `test_data.sql` (konta), `seed.sql` (klienci, produkty, wyceny) i `app_user.sql` (użytkownik `inqhub_app`, przez którego łączy się backend – może tylko odczytywać i zmieniać dane).

```bash
docker compose down      # zatrzymanie, dane zostają
docker compose down -v   # zatrzymanie i usunięcie danych (np. po zmianie schematu)
```

Konta testowe:

| Login | Hasło | Rola |
|---|---|---|
| `admin` | `demo123` | admin |
| `handlowy` | `demo123` | sales |

### 3. Backend

**Lokalnie**

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**W kontenerze** (z głównego katalogu repo)

```bash
docker build -t inq-hub-backend backend
docker run -d --name inq-hub-backend -p 8000:8000 \
  --add-host=host.docker.internal:host-gateway \
  --env-file backend/.env \
  -e "DATABASE_URL=postgresql+psycopg://inqhub_app:demo123@host.docker.internal:5432/inqhub" \
  inq-hub-backend
```

API: http://localhost:8000/api, Swagger: http://localhost:8000/docs

### 4. Frontend

**Lokalnie**

```bash
cd frontend
npm install
npm run dev
```

Aplikacja: http://localhost:5173

**W kontenerze** (z głównego katalogu repo; nginx przekazuje `/api` do backendu z `BACKEND_URL`)

```bash
docker build -t inq-hub-frontend frontend
docker run -d --name inq-hub-frontend -p 8080:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e "BACKEND_URL=http://host.docker.internal:8000" \
  inq-hub-frontend
```

Aplikacja: http://localhost:8080

Zatrzymanie kontenerów backendu i frontendu:

```bash
docker rm -f inq-hub-backend inq-hub-frontend
```

## Funkcjonalności

- Rejestracja i logowanie (role: handlowiec, administrator)
- Wyceny: tworzenie, edycja, usuwanie, statusy (wersja robocza, wysłana, zaakceptowana)
- Lista wycen z filtrowaniem po statusie i kliencie oraz podsumowaniem (liczba wycen, aktywne, łączna wartość)
- Baza klientów – przeglądanie; dodawanie, edycja i usuwanie dla administratora
- Katalog produktów do wyboru w wycenie, cena z cennika albo własna

## API

- Swagger (testowanie): http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI, np. do importu w Postmanie: http://localhost:8000/openapi.json

Dokumentacja API jest dostępna tylko lokalnie – na produkcji nginx przekazuje wyłącznie ścieżki `/api`.

Wszystkie ścieżki mają prefiks `/api`, np. `GET /api/quotes`.

| Metoda | Ścieżka | Opis | Autoryzacja | Statusy |
|---|---|---|---|---|
| POST | `/auth/register` | rejestracja, nowe konto ma rolę `sales` | – | 201, 400, 500 |
| POST | `/auth/login` | logowanie (formularz `username`, `password`), zwraca token | – | 200, 400, 401, 500 |
| GET | `/auth/me` | dane zalogowanego użytkownika | token | 200, 401, 500 |
| GET | `/health` | stan serwera i połączenia z bazą | – | 200, 503 |
| GET | `/version` | identyfikator commita wdrożonej wersji | – | 200 |
| GET | `/quotes` | lista wycen z klientem i sumą | token | 200, 401, 500 |
| GET | `/quotes/{id}` | szczegóły wyceny z pozycjami | token | 200, 400, 401, 404, 500 |
| POST | `/quotes` | utworzenie wyceny, numer nadaje serwer | token | 201, 400, 401, 500 |
| PUT | `/quotes/{id}` | zastąpienie nagłówka i pozycji wyceny | token | 200, 400, 401, 404, 500 |
| DELETE | `/quotes/{id}` | usunięcie wyceny z pozycjami | token | 204, 400, 401, 404, 500 |
| GET | `/clients` | lista klientów z pełnymi danymi | token | 200, 401, 500 |
| GET | `/clients/{id}` | szczegóły klienta | token | 200, 400, 401, 404, 500 |
| POST | `/clients` | dodanie klienta | token, admin | 201, 400, 401, 403, 500 |
| PUT | `/clients/{id}` | edycja klienta | token, admin | 200, 400, 401, 403, 404, 500 |
| DELETE | `/clients/{id}` | usunięcie klienta bez wycen | token, admin | 204, 400, 401, 403, 404, 500 |
| GET | `/products` | lista aktywnych produktów do formularza | token | 200, 401, 500 |


### Autoryzacja

Endpointy wymagające logowania przyjmują token w nagłówku `Authorization: Bearer <token>`.
W Swaggerze kliknij **Authorize** i podaj login i hasło, a token zostanie dodany do zapytań sam.
Brak tokenu daje 401, a zalogowanie bez wymaganej roli daje 403.


### Przykład zapytania (curl)

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -d "username=handlowy&password=demo123" | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

curl -X POST http://localhost:8000/api/quotes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"clientId": 2, "items": [{"productId": 1, "quantity": 500}]}'
```

## Struktura projektu

```
inq-hub/
├── .github/workflows/             # CI (ci.yml) i wdrożenie do Azure (deploy.yml)
├── backend/
│   ├── app/
│   │   ├── core/                  # konfiguracja, połączenie z bazą, bezpieczeństwo, obsługa błędów
│   │   ├── models/                # modele bazy danych
│   │   ├── routers/               # endpointy API
│   │   ├── schemas/               # walidacja danych
│   │   ├── scripts/               # init_db – tabele i dane startowe w chmurze
│   │   ├── services/              # logika biznesowa
│   │   └── main.py                # aplikacja FastAPI
│   ├── db/                        # schemat SQL, dane testowe, użytkownik aplikacji
│   ├── tests/                     # testy jednostkowe i testy API
│   ├── Dockerfile
│   └── requirements.txt
├── docs/
│   └── oidc-setup.md              # logowanie GitHub Actions do Azure (OIDC)
├── e2e/                           # testy E2E (Playwright)
├── frontend/
│   ├── src/
│   │   ├── api/                   # komunikacja z backendem
│   │   ├── components/            # komponenty wielokrotnego użytku
│   │   ├── pages/                 # widoki/strony
│   │   └── types/                 # typy danych
│   ├── Dockerfile
│   └── nginx.conf                 # serwowanie aplikacji i przekazywanie /api do backendu
├── terraform/                     # infrastruktura Azure
├── .env.example                   # wzór konfiguracji lokalnej bazy
├── docker-compose.yml             # lokalna baza danych
├── CONTRIBUTING.MD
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

Domyślna gałąź to `development`.

- `main` – wersja wdrożona na produkcję
- `development` – bieżąca praca, tu trafiają PR-y z gałęzi roboczych
- `release/*` – zamrożona wersja przed wydaniem, tylko poprawki
- gałęzie robocze: `feature/`, `fix/`, `docs/`, `chore/`


## Testy

| Rodzaj | Gdzie | Uruchomienie |
|---|---|---|
| jednostkowe | `backend/tests` | `cd backend && pytest -v` |
| API | `backend/tests/test_live_api.py` | `cd backend && LIVE_APP_URL=http://localhost:8000 pytest tests/test_live_api.py -v` |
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
