# Lingua

[![CI](https://github.com/Mafu2k/lingua/actions/workflows/ci.yml/badge.svg)](https://github.com/Mafu2k/lingua/actions/workflows/ci.yml)

Tłumacz webowy dla języka polskiego, angielskiego, niemieckiego, włoskiego i francuskiego.
Działa pod [lingua-sandy.vercel.app](https://lingua-sandy.vercel.app) i ma trzy tryby:

- **Rozmowa**: dwie osoby korzystają z jednego telefonu, każda ze swojej połowy ekranu.
  Aplikacja słucha, tłumaczy i odczytuje tłumaczenie na głos.
- **Tekst**: tekst wpisany lub wklejony, z automatycznym rozpoznaniem języka źródłowego.
- **Zdjęcie (OCR)**: zdjęcie menu, tablicy albo dokumentu, z którego aplikacja odczytuje
  i tłumaczy tekst.

## Technologie

Next.js 14 (App Router), TypeScript i Tailwind CSS. Rozpoznawanie i synteza mowy korzystają
z Web Speech API przeglądarki, a OCR działa w przeglądarce dzięki Tesseract.js. Tłumaczenie
odbywa się po stronie serwera, za wspólnym interfejsem dostawcy: DeepL albo Google Cloud, jeśli
ustawiony jest klucz API, a w przeciwnym razie darmowy zestaw zapasowy (MyMemory oraz
nieoficjalny endpoint Google), wystarczający do pracy lokalnej.

## Uruchomienie

```bash
npm install
npm run dev        # http://localhost:3000
```

Lokalnie nie jest potrzebna żadna konfiguracja. Tryb rozmowy wymaga przeglądarki opartej na
Chromium (Chrome, Edge), bo korzysta z Web Speech API, a na telefonie także połączenia HTTPS.

```bash
npm run typecheck
npm run lint
npm test           # 25 testów w Vitest
```

CI w GitHub Actions przy każdym pushu uruchamia lint, sprawdzenie typów, testy i build.

## Konfiguracja

Wszystkie zmienne są opcjonalne, opisuje je [`.env.example`](.env.example). Najważniejsze to
`DEEPL_API_KEY` albo `GOOGLE_TRANSLATE_API_KEY` dla płatnego dostawcy tłumaczeń oraz
`TRANSLATION_PROVIDER`, który wymusza konkretnego dostawcę. Można tam też ustawić limit długości
tekstu, limit zapytań i czasy oczekiwania na odpowiedź dostawcy.

## Struktura kodu

Każda funkcja w `src/features/` (`translation`, `conversation`, `ocr`) jest podzielona na
warstwy: `domain` (typy i porty), `infrastructure` (adaptery DeepL, Google, MyMemory, Tesseract
i Web Speech) oraz `ui`. Tłumaczenie ma dodatkowo warstwę `application` z przypadkiem użycia.
Endpointy w `src/app/api/` tylko walidują dane wejściowe, pilnują limitu zapytań i wywołują
przypadek użycia. O wyborze dostawcy decyduje `translation.factory.ts`.

Limit zapytań jest przechowywany w pamięci procesu. Przy kilku instancjach trzeba go przenieść
do współdzielonego magazynu, na przykład Redis.

## Wdrożenie

Aplikacja potrzebuje serwera Node dla endpointów API, więc nie zadziała na GitHub Pages.
Na Vercelu działa bez dodatkowej konfiguracji: wystarczy zaimportować repozytorium i opcjonalnie
dodać `DEEPL_API_KEY`. Repozytorium zawiera też wieloetapowy `Dockerfile`:

```bash
docker build -t lingua .
docker run -p 3000:3000 --env-file .env lingua
```

## Licencja

MIT
