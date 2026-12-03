# Lab07

## Ćwiczenie 1

### Linie `Total:` ze skanów obrazów produkcyjnych (`:prod`)

**1. `breach-checker-frontend:prod` (wszystkie podatności):**

```text
Total: 13 (HIGH: 13, CRITICAL: 0)
```

**2. `breach-checker-frontend:prod` (--ignore-unfixed):**

```text
Total: 13 (HIGH: 13, CRITICAL: 0)
```

**3. `breach-checker-backend:prod` (wszystkie podatności):**

```text
Total: 54 (HIGH: 54, CRITICAL: 0)
```

**4. `breach-checker-backend:prod` (--ignore-unfixed):**

```text
Total: 1 (HIGH: 1, CRITICAL: 0)
```

### Wnioski

Użycie opcji `--pull` nie zmieniło liczby wykrytych podatności w żadnym z obrazów, ponieważ lokalne obrazy bazowe (alpine:3.24.4 i debian:13.8) były już zainstalowane w najnowszych dostępnych wersjach. Różnica w zachowaniu flagi --ignore-unfixed wynika z tego, że dla debian:13.8 (backend) prawie wszystkie podatności (53 z 54) nie mają jeszcze opublikowanych poprawek, natomiast w alpine:3.24.4 (frontend) dla wszystkich 13 podatności w bazie Trivy widnieje już informacja o poprawce, ale nie trafiła ona jeszcze do tego wydania obrazu.

## Ćwiczenie 2

Błąd z logów:

```text
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Wynik `docker compose exec backend touch /etc/test`:

```text
touch: cannot touch '/etc/test': Read-only file system
```

Wynik `docker compose exec backend touch /tmp/test`:

```text
brak - wykonane bez błędów
```

Wynik `docker compose exec backend grep CapEff /proc/1/status`:

```text
CapEff: 0000000000000000
```

Wynik `docker compose exec backend pytest`:

```text
==================================================== test session starts ====================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                           

tests/test_check.py ........                                                                                          [100%]

===================================================== 8 passed in 0.29s =====================================================
```

`read_only: true` blokuje modyfikację głównego systemu plików kontenera, `cap_drop: [ALL]` odbiera procesom wszystkie uprzywilejowane zdolności jądra (capabilities), a `no-new-privileges:true` uniemożliwia zwiększenie uprawnień. W przeciwieństwie do `USER appuser`, które ogranicza dostęp tylko na poziomie uprawnień danego użytkownika (zostawiając zapisywalne katalogi jak `/tmp`), `read_only: true` wymusza blokadę zapisu dla całego systemu plików niezależnie od użytkownika (nawet dla root).
