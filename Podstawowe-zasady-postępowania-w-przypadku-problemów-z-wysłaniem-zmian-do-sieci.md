Zakładam, że zrobiliśmy już commita, w którym zmieniamy plik "nasz_plik" i mamy problem z automatycznym wysłaniem zmian za pomocą przycisku 'Sync'. Otwieramy konsolę gita z menu 'tools and options' (symbol trybika w prawym górnym rogu) -> 'Open in Git Shell'.
Pobieramy najnowsze zmiany z sieci.

`git pull --rebase`

(*) Jeżeli samo się nie wyświetliło, to sprawdzamy w jakim pliku są zmiany.

`git status`

Otwieramy ten plik(i) i ręcznie naprawiamy, łącząc lokalne zmiany z tymi z sieci.

`notepad.exe nasz_plik`

Po naprawieniu pliku(ów) dodajemy je jako połączone (merged). Dodatkowo sprawdzamy status, aby upewnić się, że naprawiliśmy wszystkie interesujące nas pliki.
```
git add nasz_plik
git status
```

Jeżeli wszystko jest tak, jak chcieliśmy, możemy kontynuować rebase'a.

`git rebase --continue`

Jeżeli wszystko się powiodło, to można wysłać zmiany do sieci. W przeciwnym wypadku wracamy do punktu oznaczonego gwiazdką.

`git push`