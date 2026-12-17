# Lab09

## Ćwiczenie 1

```text
log_attempts_total{found="true"} 5.0
log_attempts_total{found="false"} 4.0
# HELP log_attempts_created Liczba prob sprawdzenia hasla
# TYPE log_attempts_created gauge
log_attempts_created{found="true"} 1.797494213113777e+09
log_attempts_created{found="false"} 1.7974942932519772e+09
```

Wartości `false` z Grafany:

```text
2026-12-17 09:02:20
5
```

Wartości `true` z Grafany:

```text
2026-12-17 09:02:20
6
```

Etykietą licznika jest tylko `found`, a nie `hash_prefix`, z dwóch powodów: po pierwsze ze względów prywatności (fragmenty skrótów haseł nie powinny trafiać do metryk w Prometheusie, który nie wymaga logowania), a po drugie ze względu na liczbę szeregów czasowych (`found` ma tylko 2 wartości, a 5-znakowy `hash_prefix` to ponad milion możliwych kombinacji, co obciążyłoby pamięć Prometheusa). Po wykonaniu `docker compose up -d --build log` licznik zeruje się, ponieważ jest przechowywany w pamięci RAM procesu aplikacji, a przebudowa uruchamia nowy kontener i nowy proces od zera.

## Ćwiczenie 2

Link do zielonego uruchomienia workflow:

`https://github.com/GajewyJ/breach-checker/actions/runs/50008431591`

Wynik kroku `Usługa log zapisała próbę` (z logu joba `verify`):

```text
log-1  | log: {'time': '2026-12-17T08:18:14+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Test dymny sprawdza log usługi `log`, ponieważ w razie jej awarii backend dzięki obsłudze wyjątków i limitowi czasu i tak zwróci użytkownikowi poprawną odpowiedź. Bez tego kroku pipeline nie wykryłby, że usługa `log` przestała działać lub nie zapisuje prób.

## Ćwiczenie 3

Wynik curl przed dodaniem do bazy:

```text
{
  "found": false
}
 czas: 0.212801s
```

Wynik curl po dodaniu do bazy:

```text
{
  "found": false
}
 czas: 0.054003s
```

Wynik TTL:

```text
(integer) 268
```

Wynik DEL:

```text
(integer) 1
```

Wynik curl po usunięciu rekordu z Redisa:

```text
{
  "found": true
}
 czas: 0.071464s
```

Wynik curl po zatrzymaniu Redisa:

```text
{
  "found": true
}
 czas: 4.059190s
```

Logi backendu:

```text
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:17] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:22] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.19.0.9 - - [17/Dec/2026 08:25:23] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:27] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:33] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:38] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.19.0.9 - - [17/Dec/2026 08:25:38] "POST /check HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:43] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:48] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:54] "GET /health HTTP/1.1" 200 -
backend-1  | 127.0.0.1 - - [17/Dec/2026 08:25:59] "GET /health HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.19.0.9 - - [17/Dec/2026 08:25:59] "POST /check HTTP/1.1" 200 -
```

Backend nadal odpowiadał false, ponieważ wynik wcześniejszego zapytania został zapisany w cache Redisa i przez czas trwania TTL aplikacja zwracała go bez ponownego sprawdzania bazy. Można to naprawić na dwa sposoby: skrócić czas życia (TTL) wpisów w cache albo usuwać (unieważniać) konkretny klucz z Redisa od razu przy dodawaniu lub aktualizacji skrótu w bazie. Gdyby w funkcji find_cached nie było bloku except redis.RedisError, zatrzymanie Redisa wywołałoby nieobsłużony wyjątek i błąd serwera (HTTP 500) zamiast pobrania poprawnego wyniku bezpośrednio z bazy.
