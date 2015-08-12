# Nieco o nowej organizacji
## Podział pracy (4 kamienie milowe wg ukończenia prac procentowo)

Od nowego roku @mateunho wprowadził nowy podział prac. Każdy rozdział, nad którym pracujemy posiada w _issues_ 4 issues odpowiadające kamieniom milowym kolejno **25%**, **50%**, **75%** oraz **100%** a także jeden _issue_ ogólny (tzw. meta), **do którego commitujemy zmiany**.
Issues z procentami służą tylko do bycia otwartymi/zamkniętymi, żeby odhaczać etapy. Te ogólne issues do commitowania są już pozakładane i z przypisanymi zespołami, to te same, do których dotychczas commitowaliśmy - założone przez @annldzpl. Otwieraniem i zamykaniem milestone’owych issues **nie zajmują się** tłumacze tylko @annldz, @ewagod lub @mateunho.

## Porządek w commitach

Porządek w commitach polega na odpowiednim ich nazywaniu.

* W przypadku przekładu ma mieć taki układ:

```
Translation of chapter n #i [p%]
```

gdzie *n* to numer rozdziału, *i* to numer jego _meta_ issue, a *p* to procent ukończenia tłumaczenia pliku **wskazany przez Poedita w pasku stanu**.
W opisie commita można np. opisać dokładniej zakres ciągów, które się przetłumaczyło, dopisać swoje uwagi etc. Jeżeli zmiany w naszym commit'cie przekraczają jedną z magicznych granic procentowych (por. "Podział pracy"), to w opisie można dodać numer issue odpowiadający tej granicy. Na przykład jeżeli commitujemy zmiany zawierające w przedziale dwa etapy procentowe (było ukończone 27%, teraz będzie 83%, czyli zamykamy issue dla 50% i dla 75%), to commit będzie wyglądał tak:
```
Translation of chapter 6 #11 [83%]

This commit resolves #33 and resolves #42
```

* W przypadku recenzji ma mieć taki układ:

```
Review of chapter n #i [round r]
```

gdzie *n* to numer rozdziału poddanego recenzji, *i* to numer jego _peer review issue_, a *r* to numer przebiegu recenzji (więcej por. dalej).
W opisie commita z recenzją można ogólnie odnieść się do tłumaczenia/poprawek z poprzedniego przebiegu (“rundy”) lub wszcząć dyskusję o jakichś palących problemach.


## Wolność to nie dowolność, czyli o XML-owych znacznikach

Krótko i węzłowato: jeżeli w tekście podręcznika widzisz coś takiego <*CośTam*>*InneCoś*<*/CośTam*>, to nie jest to, jak łatwo się domyślić, jakieś zbędne dziwactwo. Są to znaczniki XML. Tekst pomiędzy znakami **<** oraz **>** (tutaj *CośTam*) musi pozostać **niezmieniony**, żeby odpowiednie oprogramowanie mogło znaczniki rozpoznać i coś z nimi zrobić. Przekładamy na polski to co jest treścią znacznika (wewnątrz bloków <…> (tutaj *InneCoś*).

## Aktualizuj swoje narzędzia - ostrz scyzoryk regularnie

Ze względu na błędy w kodowaniu plików w starszych wersjach Poedita, a także zdrowy rozsądek zawodowca - aktualizuj oprogramowanie. Potwierdzone jest, że wszelkie problemy nas dotyczące zostały zniesione od wersji **1.7.1 wzwyż**. Nie używaj starszych wersji. I aktualizuj Poedita. Najlepiej włącz aktualizacje automatyczne.

## Jak zrobić dobry commit

1. Sprawdź czy posiadasz najnowszą wersję pliku. `Rebase` Twoim przyjacielem jest. Unikaj konfliktów. Jeżeli dojdzie do konfliktu commitów w obrębie Twojego zespołu - pobierz konkurujące wersje plików i scal je za pomocą [programu do porównywania plików](http://en.wikipedia.org/wiki/Comparison_of_file_comparison_tools).

2. ~~Wykonuj commit w odpowiedniej gałęzi - każdy rozdział tłumaczenia/recenzji ma swoją gałąź.~~ (10. sierpnia 2015 repozytorium zmieniło strukturę)

3. Commituj jedynie plik, z którego nasze cudowne narzędzie ma swoją nazwę - plik .po. Jest to tekstowy plik zawierający nasz “warsztat”. Plik binarny .mo nie jest nam potrzebny a tylko zaśmieca strukturę i dodaje roboty koordynatorowi.

4. Zwróć uwagę na meta-informacje pliku - sprawdź ustawienia Poedita (por. za chwilę) oraz upewnij się, że korzystasz z najnowszej jego wersji. W momencie pisania tego tekstu była to wersja 1.7.4.
Aby odpowiednio wszystko współdziałało ustalamy jedną (notabene słuszną) konfigurację plików. Aby ją przejrzeć i zmodyfikować wejdź w **File** > **Preferences** > **Advanced**. Zastosuj poniższe ustawienia:
  * *Line endings*: **Unix**
  * **odznacz** *Wrap at*
  * **odznacz** *Preserve formatting of existing files*

## O recenzowaniu

Recenzja rozdziału zazwyczaj nie polega na jednym commicie ze 100% przekładu, jednym commicie z uwagami recenzenta i kolejnym ze wszelkimi poprawkami “na gotowe”. Recenzje przebiegają rundami. Do zakończenia prac nad rozdziałem ma miejsce odbijanie piłeczki na linii tłumacz-recenzent dopóty, dopóki jakość nie będzie wystarczająca.
Miejscem do dyskusji nad pojedynczymi zdaniami czy wyrażeniami w tłumaczeniu są komentarze wbudowane w pliki .po - Poedit umożliwia łatwe ich dodawanie.
Z każdą rundą usuwamy poprzedni komentarz dla danego ciągu znaków i wpisujemy tam nowy - uwzględniający naniesione zmiany i podjęte decyzje (w przypadku, kiedy nie wprowadzamy zmian, wystarczy usunąć poprzedni komentarz). Po stronie recenzentów częstym zwyczajem jest wpisywanie __rev.__ lub __rec.__, aby zaznaczyć komentarz odnoszący się do recenzji. Dobrą praktyką jest również dodawanie __swojego imienia/inicjałów/pseudonimu__ tak, aby można było łatwo rozpoznać kto wprowadził ostatnie zmiany. Rundy odpowiednio numerujemy w tytule commita z recenzją (wg wzoru por. w “Porządek w commitach”).