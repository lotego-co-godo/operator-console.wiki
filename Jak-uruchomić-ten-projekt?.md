# Jak uruchomić ten projekt?

### 1. Musisz mieć zainstalowany **git**. 

Możesz go pobrać tutaj: https://git-scm.com/downloads. 

Po instalacji zresetuj komputer.

Dla wygodniejszej pracy możesz zainstalować też GitHub Desktop: https://desktop.github.com/.

### 2. Musisz mieć zainstalowany **Node.js** w wersji **14.15.1**.

Możesz go pobrać tutaj: https://nodejs.org/en/.

Po instalacji zresetuj komputer.

### 3. Sklonuj to repozytorium.

Jeśli masz GitHub Desktop:
1. Otwórz GitHub Desktop
2. Wybierz **Clone a repository from the Internet...**
3. Wybierz zakładkę **URL**
4. Wklej `https://github.com/lotego-co-godo/operator-console.git` w pole **URL or username/repository**
5. W polu niżej wybierz lokalizacje, gdzie ma być zapisany projekt
6. Naciśnij **Clone**

Jeśli nie masz GiHub Desktop:
1. Otwórz wiersz poleceń w lokalizacji gdzie ma być zapisany projekt
2. Wykonaj polecenie `git clone https://github.com/lotego-co-godo/operator-console.git`

### 4. Zainstaluj pakiety zależne

Możesz to zrobić, wykonując polecenie `npm install` **wewnątrz folderu projektu**.

### 5. Uruchom aplikacje

Możesz to zrobić, wykonując polecenie:
- `npm run dev-win-x64` dla 64-bitowego systemu Windows
- `npm run dev-linux` dla systemów Linux

**wewnątrz folderu projektu**