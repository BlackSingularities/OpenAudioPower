<!-- header:start -->
<h1 align="center">OpenAudioPower</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openaudiopower"><img src="docs/readme/icon.png" alt="OpenAudioPower" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Nagrywanie, montaż i rozbicie dowolnej piosenki na wokal i instrumenty.</strong><br>
  <em>Recording, editing and splitting any song into vocals and instruments.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openaudiopower"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenAudioPower?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="OpenAudioPower – Sześć ścieżek z jednego utworu (Windows)" width="860">
</p>
<!-- header:end -->

Studio do nagrywania, edycji, przetwarzania i separacji dźwięku dla Windows (Rust + Tauri 2 + Svelte 5).

## Funkcje
- **Wielościeżkowa oś czasu**: klipy, przycinanie, przenoszenie między ścieżkami, narastanie i wygaszanie, automatyczny crossfade nachodzących klipów, dzielenie, kopiowanie, duplikowanie, pętla, siatka (sekundy / takty), cofanie i ponawianie z listą historii (Ctrl+H).
- **Mikser jak w DAW**: szyny (Ctrl+Shift+T), wyjście ścieżki na szynę, wysyłki pre/post (np. jeden wspólny pogłos), sidechain w kompresorze (ściszanie muzyki pod głosem), grupy ścieżek ze wspólnym suwakiem, wyciszeniem i solo, solo podążające za routingiem, kompensacja opóźnień wtyczek przy odtwarzaniu i eksporcie, zamrażanie ścieżek.
- **Etykiety** jak w Audacity: punkty i zakresy z opisem (Ctrl+L), lista etykiet, import i eksport plików etykiet Audacity (.txt), eksport wielu plików według etykiet.
- **Ołówek** (P): rysowanie pojedynczych próbek po przybliżeniu, np. do ręcznego usunięcia trzasku.
- **Generatory** (Ctrl+Shift+G): ton (sinus, prostokąt, piła, trójkąt), przemiatanie, szum biały / różowy / brązowy, DTMF, ścieżka klików, cisza.
- **Nagrywanie** z dowolnego wejścia (WASAPI), metronom, podgląd poziomu na żywo, punch-in w zakresie pętli z odtwarzaniem wstępnym, nagrywanie z timerem (start o godzinie lub za N minut, określony czas).
- **Import**: MP3, FLAC, WAV, OGG/Vorbis, M4A/AAC, ALAC, AIFF, CAF, MKV/WebM.
- **Separacja ścieżek**: HT-Demucs (6 ścieżek: wokal, perkusja, bas, gitara, pianino, reszta albo 4 ścieżki) przez ONNX Runtime, lokalnie. Modele (136–166 MB) są pobierane na żądanie. Jest też szybki tryb DSP, który nie wymaga pobierania.
- **Efekty w czasie rzeczywistym** na ścieżkach i masterze: korektor parametryczny (pasma mid/side, tryb liniowej fazy), korektor dynamiczny, tilt EQ, Match EQ do nagrania wzorcowego, filtry (w tym analogowy ladder, auto-filtr / wah, formantowy, grzebieniowy), kompresor, kompresor trzypasmowy, limiter true-peak, clipper, bramka, de-esser, kształtowanie transjentów, pogłos, delay, poszerzenie Haasa, chorus, flanger, phaser, tremolo, vibrato, modulator pierścieniowy, saturacja, exciter, symulacja taśmy, bit crusher, narzędzie stereo, imager stereo w pasmach, gotowe presety.
- **Przetwarzanie**: normalizacja (szczyt / LUFS / RMS), wzmocnienie, redukcja szumu (z profilem), usuwanie trzasków, odbudowa przesterów, usuwanie przydźwięku sieci, tłumienie głosek wybuchowych, wyrównanie głośności (leveler), skracanie pauz wewnątrz nagrania, zmiana wysokości, rozciąganie w czasie, płynna zmiana tempa i wysokości, Paulstretch, prędkość, powtarzanie, zmiana częstotliwości próbkowania, odwracanie, usuwanie składowej stałej, mono/stereo i inne.
- **Analiza**: EBU R128 (LUFS, LRA, true peak), RMS, korelacja, tempo (BPM), tonacja, spektrogram, analizator widma na żywo.
- **Eksport**: WAV 16/24/32f, FLAC 16/24, MP3 (LAME), M4A/AAC (koder Windows), Ogg Vorbis i Opus; cały miks, zaznaczenie, pętla, każda ścieżka osobno albo wiele plików według etykiet; normalizacja do streamingu, podcastu lub broadcastu.
- **Automatyzacja** głośności i panoramy na każdej ścieżce: punkty rysowane na osi czasu, działają przy odtwarzaniu i eksporcie; Auto Duck tworzy krzywą ściszającą muzykę pod głosem.
- **Czysta mowa (AI)**: DeepFilterNet3 wbudowany w aplikację (bez pobierania, na procesorze) usuwa szum tła z nagrań głosu, a tłumienie późnego pogłosu zmniejsza echo pomieszczenia.
- **Edytor spektralny** (Ctrl+Shift+R): zaznaczasz na spektrogramie kaszel, dzwonek albo pisk i wypełniasz to miejsce tłem albo tylko je wyciszasz.
- **Remiks** (Ctrl+Shift+M): karaoke jednym kliknięciem (Ctrl+Shift+K), a cappella, osobne suwaki wokalu, perkusji, basu, gitary, pianina i reszty, zmiana tonacji samego podkładu i zgranie remiksu do nowej ścieżki.
- **Wtyczki VST3 i CLAP** jako efekty na ścieżkach i masterze: skanowanie folderów, własne okna wtyczek, stan zapisywany w projekcie. Każda wtyczka działa w osobnym procesie (`oap-plughost.exe`), więc jej awaria albo zawieszenie nie zamyka programu – slot przepuszcza wtedy dźwięk bez zmian i można go uruchomić ponownie.
- **Przetwarzanie wsadowe** (Ctrl+B): ten sam łańcuch operacji i efektów na wielu plikach albo całym folderze, z konwersją formatu.
- **Projekty `.oap`**: JSON plus folder z audio w FLAC.
- Zgłaszanie błędów i sugestii oraz sprawdzanie aktualizacji przez redzikowski.com (tak samo jak w pozostałych aplikacjach).

## Budowanie
```
npm install
npx tauri dev      # tryb deweloperski
npx tauri build    # instalator NSIS
```
Wymagany toolchain MSVC (`rust-toolchain.toml`). ONNX Runtime jest linkowany statycznie, a `DirectML.dll` trafia do instalatora.

Autor: [redzikowski.com](https://redzikowski.com)

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/windows.png" alt="OpenAudioPower – Windows" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openaudiopower">redzikowski.com/portfolio/openaudiopower</a></p>
<!-- posters:end -->
