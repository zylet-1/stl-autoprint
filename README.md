# STL AutoPrint

Aplikacja Rinkhals dla drukarki Anycubic Kobra 3 V2 (i innych Kobra
z Rinkhals): wykrywa pliki **.stl** na drukarce albo pendrive USB
i sama generuje z nich **.gcode**, który pojawia się na liście plików
do druku (Moonraker/Mainsail, ekran drukarki).

## Jak to działa

- Aplikacja co 5 sekund skanuje katalog `gcodes` Moonrakera oraz dysk
  USB (`/mnt/udisk`).
- Dla każdego nowego lub zmienionego pliku `.stl` prosty slicer
  w Pythonie generuje `.gcode` o tej samej nazwie bazowej w katalogu
  `gcodes`.
- Model jest centrowany na stole 255×255 mm i stawiany na stole.
  Warstwy 0,2 mm, obrysy z przecięć trójkątów, wypełnienie liniowe
  co 2,5 mm naprzemiennie X/Y, dysza 0,4 mm, filament 1,75 mm.
- Start: wybór slotu ACE Pro, nagrzewanie stołu i dyszy, home,
  purge line.

## Ustawienia i end g-code

Strona ustawień: `http://IP-DRUKARKI:7131/`

- slot ACE Pro (1–4, domyślnie 3),
- temperatury stołu i dyszy,
- wysokość warstwy,
- **end g-code** — własny G-code doklejany na końcu każdego
  wygenerowanego pliku, np. melodia buzzera M300 po zakończeniu
  wydruku. Domyślnie wpisana jest melodia M300 Oskara.

Ustawienia zapisują się w `settings.json` w katalogu aplikacji.
Po zmianie ustawień pliki STL są przeliczane od nowa.

Endpointy: `GET /` (strona), `GET/POST /settings`, `GET /status`.

## Instalacja (.swu)

Wymagany zainstalowany Rinkhals.

1. Pobierz plik .swu dla swojego modelu:
   - `app-stl-autoprint-k2p-k3.swu` — Kobra 2 Pro / 3 / 3 V2
   - `app-stl-autoprint-ks1.swu` — Kobra S1
   - `app-stl-autoprint-k3m.swu` — Kobra 3 Max
2. Skopiuj go na pendrive FAT32 jako `aGVscF9zb3Nf/update.swu`.
3. Włóż pendrive do włączonej drukarki i poczekaj na piknięcie.
4. Włącz aplikację **STL AutoPrint** w Manage apps.

## Ograniczenia prostego slicera

To nie jest zamiennik Anycubic Slicer Next / Orca. Slicer jest celowo
prosty, bo działa na słabym procesorze drukarki:

- brak podpór (supportów) — modele z nawisami wyjdą słabo,
- jeden obrys (ściana), wypełnienie liniowe co 2,5 mm,
- brak brimu/raftu, brak mostów (bridging),
- jeden kolor/filament (wybrany slot ACE),
- duże modele z wieloma trójkątami tną się dłużej.

Do poważnych wydruków nadal tnij w slicerze na komputerze.
STL AutoPrint jest do szybkich, prostych modeli prosto z pendrive'a.
