> Przez publiczne mam na myśli takie, że może być zmodyfikowane w dowolnej chwili bez naszej wiedzy.

Jeżeli pracujemy na opisanym repo (np. gałęzie: *master* lub *wheezy/master*), to polecam zrezygnowanie z używania funkcji apki GitHuba (GUI) i przerzucenie się na terminal (CLI).
Komendy do poprawnej synchronizacji z wersją zdalną:
> jeżeli jeszcze nie jesteśmy na poprawnej gałęzi

```
git checkout gałąź_robocza
```
> modyfikacja interesujących nas plików

```
notepad.exe nasz_plik
git add nasz_plik
git commit
git pull --rebase
git push
```

A, pamiętajcie również, że istnieje funkcja [`git stash`](http://git-scm.com/docs/git-stash), która pozwala "odłożyć" pracę na bok bez robienia commita.