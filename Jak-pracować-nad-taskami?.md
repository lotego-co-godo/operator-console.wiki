By móc pracować nad projektem, musisz najpierw umieć go uruchomić, więc jeśli jeszcze nie przeczytałeś "[Jak uruchomić ten projekt?](https://github.com/lotego-co-godo/operator-console/wiki/Jak-uruchomi%C4%87-ten-projekt%3F)", to zrób to teraz.
<br/><br/>

### 1. Przeczytaj issue dotyczący taska
Znajdziesz tam istotne informacje, które pomogą ci go wykonać.
<br/><br/>

### 2. Przełącz się na branch dotyczący twojego taska
Możesz to zrobić poprzez GitHub Desktop. Na samej górze, po lewej stronie znajdziesz rozwijaną listę podpisaną _Current branch_. Musisz wybrać z niej branch dotyczący twojego taska. Możesz rozpoznać go po numerze, przypisanym do twojego issue, np. jeżeli twój issue ma nr. `12`, to nazwa brancha będzie zaczynać się od `#12`.
<br/><br/>

### 3. Zacznij pracę nad taskiem
Otwórz projekt w swoim ulubionym IDE lub edytorze tekstu i dokonaj w kodzie zmian, potrzebnych do spełnienia wymagań taska.
<br/><br/>

### 4. Przetestuj swój kod
Możesz zrobić to ręcznie lub w **sposób zautomatyzowany**. By uruchomić automatyczne testy, wykonaj polecenie `npm run test` **wewnątrz folderu projektu**, a następnie naciśnij przycisk `a` na klawiaturze. Jeżeli wszystkie testy przeszły (passed), to oznacza, że twój kod działa poprawnie.
<br/><br/>

### 5. Utwórz commit
Możesz to zrobić przy użyciu GitHub Desktop. Po lewej stronie znajdziesz listę plików, wybierz je wszystkie. Następnie w polu _Summary_ opisz krótko swoje zmiany. O tym jak poprawnie pisać **opisy commitów** możesz poczytać [tutaj](https://chris.beams.io/posts/git-commit/).
<br/><br/>

### 6. Prześlij swoje zmiany do naszego repozytorium
Możesz to zrobić naciskając przycisk _Push origin_ w GitHub Desktop.
<br/><br/>

### 7. Utwórz Pull Request
Tę operację wykonuję się w przeglądarce internetowej:
1. Wejdź w [ten link](https://github.com/lotego-co-godo/operator-console/compare/)
2. Jako _base_ wybierz `master`, a jako _compare_ twój branch
3. Naciśnij _Create pull request_
<br/><br/>

Teraz twój kod musi zostać zaakceptowany. Śledź swój **pull request**, by być na bieżąco z aktualizacjami jego statusu.