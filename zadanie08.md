# Lab08

## Zadanie 1 - frontend w pipeline

Link do nieudanego workflow'u: `https://github.com/GajewyJ/breach-checker/actions/runs/48502996466`

Linia błędu `html-hint`: `ERROR: failed to build: failed to solve: process "/bin/sh -c htmlhint index.html" did not complete successfully: exit code: 1`

Link do poprawnego workflow'u: `https://github.com/GajewyJ/breach-checker/actions/runs/48503320815`

Wcześniej z rejestru pobierano tylko gotowy obraz `backend`, natomiast `frontend` był budowany lokalnie na runnerze z kodu źródłowego. Po rozszerzeniu `docker-compose.ci.yml` o pole `image:` dla obu usług, test dymny uruchamia oba gotowe obrazy z rejestru - dokładnie te same, które trafią na produkcję.

## Zadanie 2

Link do nieudanego workflow'u: `https://github.com/GajewyJ/breach-checker/actions/runs/48504546822`

Link do poprawnego workflow'u: `https://github.com/GajewyJ/breach-checker/actions/runs/48504878704`

Po nieudanym uruchomieniu tag latest backendu nadal wskazywał na poprzedni, działający obraz (zamiast na wadliwą wersję z `127.0.0.1`). Jest to kluczowe, ponieważ domyślnie `docker pull` bez podanego tagu pobiera właśnie `:latest` - dzięki temu użytkownik lub serwer produkcyjny nigdy nie pobierze zepsutego obrazu, który nie przeszedł testów dymnych.
