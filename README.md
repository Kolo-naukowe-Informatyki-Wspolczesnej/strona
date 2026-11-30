# Strona Koła Naukowego Informatyki Współczesnej (KNIW)

Repozytorium oficjalnej strony internetowej **Koła Naukowego Informatyki Współczesnej** przy Wydziale Nauk Technicznych i Ekonomicznych Collegium Witelona w Legnicy.  
Strona jest zbudowana w oparciu o system **Quarto** i automatycznie publikowana na **GitHub Pages**.

---

## Struktura projektu

```text
├── _quarto.yml          # Główna konfiguracja strony (menu, stopka, motyw)
├── custom.scss          # Style niestandardowe (tryb jasny i układ kart)
├── dark.scss            # Style dla trybu ciemnego
├── index.qmd            # Strona główna
├── projects.qmd         # Siatka wszystkich projektów
├── article.qmd          # Lista artykułów i aktualności
├── contact.qmd          # Kontakt, zarząd, Discord oraz mapa uczelni
├── assets/              # Logotypy i wspólne grafiki
├── projects/            # Podstrony poszczególnych projektów
│   ├── _template.qmd    # Szablon nowego projektu (ignorowany przy publikacji)
│   └── esp32-robot.qmd  # Przykładowy opublikowany projekt
└── article/             # Wpisy i relacje z wydarzeń
    ├── _template.qmd    # Szablon nowego artykułu (ignorowany przy publikacji)
    └── sample.qmd       # Przykładowy wpis

```

---

## Jak dodać swój projekt lub artykuł?

1. **Skopiuj odpowiedni szablon:**

- Dla projektu: skopiuj `projects/_template.qmd` i zapisz pod nową nazwą bez podkreślnika na początku (np. `projects/gra-vr.qmd`).
- Dla artykułu: skopiuj `article/_template.qmd` i zapisz pod nową nazwą (np. `article/relacja-hackathon.qmd`).

2. **Uzupełnij nagłówek YAML na górze pliku:**

- Zmień `title`, `description`, `author`, `date` oraz `categories`.
- **Usuń linijkę `draft: true**` — w przeciwnym razie wpis nie pojawi się na opublikowanej stronie.

3. **Dodaj zdjęcia (opcjonalnie):**

- Obrazki umieść np. w `assets/` lub w podfolderze obok pliku `.qmd` i podepnij w polu `image: ścieżka/do/pliku.jpg`.

4. **Wyślij zmiany na GitHuba:**

- Zrób `commit` i `push` na gałąź `main` (lub otwórz Pull Request). GitHub Actions automatycznie zbuduje i zaktualizuje stronę w ciągu 1–2 minut.

---

## Uruchomienie podglądu lokalnie

1. Zainstaluj [Quarto CLI](https://quarto.org/docs/get-started/).
2. Sklonuj repozytorium i uruchom lokalny serwer podglądu w katalogu projektu:

```bash
quarto preview

```

Strona otworzy się w przeglądarce pod adresem `http://localhost:4200` i będzie odświeżać się na żywo po każdym zapisaniu pliku.

---

## Kontakt

Masz pytania techniczne lub chcesz dołączyć do zespołu rozwijającego stronę?

Zajrzyj na nasz uczelniany serwer skontaktuj się z zarządem przez zakładkę **Kontakt** na stronie koła.
