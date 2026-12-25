# Pieriewodczarka

Twoja osobista tłumaczka z dwacza. Userscript, który tłumaczy posty z [2ch.org](https://2ch.org/b/) na polski i pomaga przy tym uczyć się rosyjskiego.

## Co potrafi

**Tłumaczenie całych postów.** Szary przycisk przy każdym poście podmienia jego tekst na polski. Drugie kliknięcie przywraca oryginał.

**Tłumaczenie szczegółowe.** Zaznacz fragment albo najedź myszką na zdanie w przetłumaczonym poście i naciśnij `Q`. W okienku zobaczysz:
- tłumaczenie,
- polską transkrypcję według zasad PWN,
- oryginał z częściami mowy oznaczonymi kolorami (wymaga AI).

Najechanie na słowo podświetla je w oryginale i transkrypcji, a po analizie AI także w tłumaczeniu.

**Słownik.** Kliknij rosyjskie słowo w okienku, żeby zobaczyć jego znaczenie, tabelę odmiany z akcentami, a przy czasownikach także parę aspektową i rekcję. Odmiana i akcenty pochodzą z angielskiego Wikisłownika. Gdy słowa tam nie ma, może je podać AI, a skrypt to zaznacza.

**Odsłuch.** Syntezator czyta tekst w tempie zwykłym lub wolnym. Dla części słów są też nagrania ludzi z Wikisłownika.

**Ściągawka z cyrylicy.** Można ją przeciągnąć w dowolne miejsce. Gdy jest widoczna, litera pod myszką podświetla się w tekście i na ściągawce.

**Slang bez cenzury.** AI ma tłumaczyć wiernie, razem z wulgaryzmami i slangiem dwacza.

Skrypt dopasowuje kolory i czcionkę do skórki strony.

## Instalacja

1. Zainstaluj [Tampermonkey](https://www.tampermonkey.net/).
2. Utwórz w nim nowy skrypt, zastąp całą zawartość kodem z pliku `dwaczaka-pieriewodczarka.user.js` i zapisz (`Ctrl+S`).
3. Odśwież dwacza. W prawym górnym rogu pojawi się przycisk „Pieriewodczarka” z opcjami.

Skrypt jest sprawdzany w Firefoksie. W Chrome i pokrewnych przeglądarkach trzeba dodatkowo włączyć „Allow User Scripts” w ustawieniach rozszerzenia Tampermonkey albo tryb dewelopera ([instrukcja](https://www.tampermonkey.net/faq.php?q=Q209)).

Aktualizacja: podmień kod w Tampermonkey na nowy i odśwież stronę.

## Skróty

| Klawisz | Działanie |
| --- | --- |
| `Q` | tłumaczenie szczegółowe |
| `E` | to samo przez Google Translate, bez zużywania limitu AI |
| `W` | odsłuch, gdy okienko jest otwarte |
| `R` | pokazuje lub ukrywa ściągawkę |
| `Esc` | zamyka okienko |

Wszystkie poza `Esc` można zmienić w opcjach. Skróty nie działają podczas pisania w polach tekstowych.

## Tłumacze i klucze API

Od razu po instalacji działa Google Translate, bez żadnego klucza. Gemini lepiej radzi sobie ze slangiem i potrafi analizować zdania, ale wymaga własnego klucza, który można utworzyć za darmo.

**Gemini**
1. Utwórz klucz na [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. W opcjach skryptu ustaw „Tłumacz” na „Gemini” i wklej klucz w pole „Klucz API”.
3. Kliknij „Sprawdź”.

**Groq (zapasowy, nieobowiązkowy)**
1. Utwórz klucz na [console.groq.com/keys](https://console.groq.com/keys).
2. Wklej go w sekcji „Zapas, gdy Gemini zawiedzie: Groq”.
3. Kliknij „Sprawdź Groq”.

Gdy Gemini zawiedzie lub wyczerpie limit, skrypt przechodzi na Groqa, a potem na Google Translate. Do AI wraca sam, gdy limit się odnowi.

Automatyczne kolorowanie części mowy to dodatkowe zapytanie do AI przy każdym tłumaczeniu szczegółowym. Żeby oszczędzać limit, wyłącz je w opcjach i używaj napisu „Pokaż części mowy” tylko wtedy, gdy go potrzebujesz.

## Prywatność

- Klucze są zapisane w Tampermonkey na twoim komputerze i trafiają tylko do usługi, do której należą. Nikomu ich nie pokazuj.
- Tłumaczony tekst jest wysyłany do Google (Translate lub Gemini) albo Groqa. Przy tłumaczeniu fragmentu AI może dostać też resztę posta jako kontekst. Odsłuch korzysta z Google, a kliknięte słowa są sprawdzane w Wikisłowniku.
- Według [regulaminu Gemini API](https://ai.google.dev/gemini-api/terms) treści z darmowej wersji mogą służyć do ulepszania produktów Google. Wyjątkiem są użytkownicy z Europejskiego Obszaru Gospodarczego, Szwajcarii i Wielkiej Brytanii. Mimo to nie tłumacz w ten sposób prywatnych danych.
- Regulamin Gemini API wymaga ukończenia 18 lat.

## Ograniczenia

- AI i Google Translate mogą się mylić, zwłaszcza przy slangu.
- Okienko tłumaczy naraz do 3000 znaków, a przycisk przy poście do około 15 000.
- Kolory części mowy działają w tekstach do 200 słów.
- W przetłumaczonym poście może zniknąć część formatowania, na przykład pogrubienie albo spoiler. Oryginał pozostaje nienaruszony.
