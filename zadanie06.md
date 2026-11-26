# Lab06

## Zadanie 1

Wynik ```docker compose exec backend pytest -v```:

```[]
docker compose exec backend pytest -v
================================================== test session starts ==================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                                                       

tests/test_check.py::test_leaked_hash_is_found PASSED                                                             [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                        [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                               [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                                   [ 50%]
tests/test_check.py::test_uppercase_leaked_hash_is_found PASSED                                                   [ 62%]
tests/test_check.py::test_hash_too_short_is_rejected PASSED                                                       [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                         [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                                        [100%]

=================================================== 8 passed in 0.26s ===================================================
```

Wynik ```docker compose exec backend pytest```:

```[]
docker compose exec backend pytest
================================================== test session starts ==================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                       

tests/test_check.py ....F...                                                                                      [100%]

======================================================= FAILURES ========================================================
__________________________________________ test_uppercase_leaked_hash_is_found __________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_leaked_hash_is_found(client):
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:27: AssertionError
================================================ short test summary info ================================================
FAILED tests/test_check.py::test_uppercase_leaked_hash_is_found - assert 400 == 200
============================================== 1 failed, 7 passed in 0.37s ==============================================

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
```

Testy z zajęć przekazywały w żądaniach wyłącznie skróty zapisane małymi literami, przez co wielkość znaków w ogóle nie była sprawdzana. Po usunięciu `.lower()` te konkretne dane wejściowe nadal pasowały do wyrażenia regularnego `[0-9a-f]{40}` i poprawnie odnajdywały dane w bazie, ukrywając błąd.

## Zadanie 2

Wynik `curl`:

```[]
HTTP 500
```

Wynik `docker compose ps -a`:

```[]

NAME                        IMAGE                     COMMAND                  SERVICE    CREATED          STATUS                          PORTS
breach-checker-backend-1    breach-checker-backend    "flask --app app run…"   backend    26 minutes ago   Exited (1) 31 seconds ago       
breach-checker-db-1         postgres:16-alpine        "docker-entrypoint.s…"   db         26 minutes ago   Exited (0) About a minute ago   
breach-checker-frontend-1   breach-checker-frontend   "/docker-entrypoint.…"   frontend   26 minutes ago   Up 26 minutes                   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

Wynik ```docker inspect``` po restarcie:

```[]
exited 1
```

Tabela porównująca tę awarię z blokadą z kroku 4:

| Kryterium | Awaria (wyłączona baza danych) | Blokada (zablokowana tabela w bazie) |
| :--- | :--- | :--- |
| **Status w `docker compose ps`** | Po restarcie: `Exited (1)` (przed restartem: `Up (healthy)`) | `Up (healthy)` |
| **CPU w `docker stats`** | Brak odczytu (`0.00%` / `--`, proces zatrzymany) | Bliskie `0%` (proces działa, ale czeka na odpowiedź z bazy) |
| **Ostatnie linie logów** | Traceback z wyjątkiem `psycopg2.OperationalError` | `check: hash=7c4a8...` (urwane w połowie obsługi żądania, brak wpisu `POST /check ... 200`, ale `GET /health` nadal zwraca `200`) |
| **Co dostał klient** | Kod `HTTP 500` wraz ze stroną debuggera Flaska (`blad.html`) zawierającą traceback | Przekroczenie czasu oczekiwania: komunikat „Brak połączenia z backendem” (`HTTP 504 Gateway Time-out` z nginxa) |
| **Po jakim czasie** | Niemal natychmiast (kilka sekund, po nieudanej próbie połączenia z hostem `db`) | Po 60 sekundach (domyślny timeout proxy w nginx) |

Plik `blad.html` zawierał interaktywną stronę błędu debuggera ze śladem stosu (traceback), fragmentami kodu źródłowego aplikacji (`app.py`) oraz nazwami używanych bibliotek i zmiennych. Na serwerze produkcyjnym ta odpowiedź byłąby zagrożeniem bezpieczeństwa, ponieważ ujawnia ona atakującemu architekturę systemu, ścieżki plików i szczegóły kodu, a dodatkowo debugger Flaskaudostępnia konsolę pozwalającą na wykonanie dowolnego kodu Pythona na serwerze (chronioną jedynie kodem PIN).

## Zadanie 3

Wynik `http://localhost:8080/nginx.conf` przed poprawką:

```[]
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
```

Wynik `http://localhost:8080/nginx.conf` po poprawce:

```[]
HTTP/1.1 404 Not Found
Server: nginx/1.31.10
Date: Thu, 26 Nov 2026 08:08:43 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive
```

Obraz produkcyjny frontendu nie ma tego problemu, ponieważ w produkcyjnym Dockerfile kopiowane są tylko wybrane pliki, a te które nie powinny trafić na stronę (np. konfiguracja serwera nginx) nie trafiają na nią. Udostępnienie całego katalogu w publicznym folderze serwera WWW wystawia wszystkie znajdujące się w nim pliki konfiguracyjne, skrypty, pliki ukryte (np. .env, .git) czy kod źródłowy, co ułatwia atakującym poznanie infrastruktury i kradzież danych.
