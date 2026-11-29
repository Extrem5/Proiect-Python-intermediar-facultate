# Tema Intermediara - Python (Anul 2)

Rezolvare pentru tema de parcurs la disciplina Python, realizata in cadrul echipei **E69**.

* **Repository GitHub:** https://github.com/Extrem5/Proiect-Python-intermediar-facultate
* **Link intrebari AI :** https://share.gemini.google/iF4ZKiIXVIjn

## Parametrii calculati

* **X = 5** (numarul de litere din prenume) -> `X % 6 = 5`
* **Y = 8** (numarul de litere din numele de familie) -> `Y // 5 = 1` manager, `Y // 6 = 1` task

## Structura proiectului

* `employee.py` - Contine clasa de baza `Employee` si clasa derivata `Manager` (Problema 1).
* `test_employee.py` - Contine testele unitare scrise cu `pytest` pentru verificarea claselor `Employee` si `Manager`.
* `grafice.py` - Importa datele din `data.csv` si genereaza graficele cerute (Problema 2).
* `data.csv` - Setul de date folosit pentru vizualizare.
* `requirements.txt` - Lista pachetelor Python necesare (alternativa cu versiunile exacte).

## Instalare si rulare (Prerequisites & Run)

### 1. Clonarea proiectului de pe GitHub
Deschide un terminal (Command Prompt sau PowerShell) in folderul unde doresti sa salvezi proiectul si ruleaza:

    git clone https://github.com/Extrem5/Proiect-Python-intermediar-facultate.git
    cd Proiect-Python-intermediar-facultate

### 2. Crearea si activarea mediului virtual (`venv`)
Pentru a izola pachetele proiectului de restul sistemului, creeaza un mediu virtual:

    python -m venv venv

Apoi activeaza mediul virtual in functie de terminalul folosit:

* **In Command Prompt (cmd):**

      venv\Scripts\activate.bat

* **In PowerShell:**

      .\venv\Scripts\Activate.ps1

*(Nota: Daca in PowerShell apare o eroare de tip `ExecutionPolicy`, se poate rula inainte comanda: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`)*

Dupa activare, la inceputul liniei din terminal va aparea prefixul `(venv)`.

### 3. Instalarea librariilor necesare
Cu mediul virtual activat, instaleaza direct librariile folosite in proiect (pentru a instala ultimele versiuni compatibile, fara constrangeri de versiune):

    pip install pandas matplotlib pytest

*Alternativ, daca se doreste instalarea versiunilor exacte folosite la dezvoltare, se poate rula:*

    pip install -r requirements.txt

### 4. Rularea problemelor si a testelor
Asigura-te ca te afli in directorul radacina al proiectului (unde se afla si fisierul `data.csv`):

* **Problema 1:**

      python employee.py

* **Problema 2:**

      python grafice.py

* **Rularea testelor automate (`pytest`):**

      pytest -v

## Detalii de implementare

### Problema 1 (`employee.py`)
* Am creat clasa `Manager(Employee)` cu variabila de clasa `mgr_count = 0` pentru numararea instantelor create.
* Constructorul `__init__` preia `name, salary, task, position, department`, apeleaza `super().__init__(name, salary)` si actualizeaza dictionarul `self.tasks` cu task-urile primite.
* Deoarece `X % 6 == 5`, am suprascris metoda `display_employee()` in `Manager` pentru a afisa doar valorile task-urilor (`list(self.tasks.values())`).
* La final am apelat `display_employee()` pe instantele create si am afisat `empCount` atat prin instanta de tip `Employee`, cat si prin cea de tip `Manager`.

### Testarea cu `pytest` (`test_employee.py`)
* Am integrat teste unitare pentru Problema 1 folosind framework-ul `pytest`.
* Functii de test implementate (`test_*`) folosesc instructiunea `assert` pentru a verifica automat:
  * initializarea corecta a atributelor unui obiect `Manager` (`name`, `salary`, `position`, `department`, `tasks`);
  * functionarea metodei mostenite `modify_task()` (actualizarea unui task existent si adaugarea unui task nou cu status implicit `"New"`);
  * output-ul metodei suprascrise `display_employee()` pentru clasa `Manager` folosind fixture-ul `capsys` din `pytest`.

### Problema 2 (`grafice.py`)
* Am citit fisierul `data.csv` cu `pandas.read_csv()`.
* Am generat 3 grafice separate folosind `DataFrame.plot()` si `matplotlib.pyplot.show()`:
  1. Toate inregistrarile pentru coloanele `Durata`, `Puls`, `MaxPuls`, `Calorii`.
  2. Primele 5 inregistrari (`head(5)`) pentru `Durata`, `Puls`, `Calorii`.
  3. Ultimele 8 inregistrari (`tail(8)`) pentru `Durata` si `Puls`, configurate conform regulii `X % 6 == 5` cu culorile verde si albastru (`color=['green', 'blue']`) si marker diamant (`marker='D'`).

## Referinte

* Materialele de curs si laborator (clasa `Employee`, fisierul `data.csv`, `calp.python.extras`)
* Documentatia Pandas (`DataFrame.plot`, `head`, `tail`): https://www.w3schools.com/python/pandas/default.asp
* Documentatia Matplotlib (culori si markeri): https://www.w3schools.com/python/matplotlib_intro.asp
* Documentatia Pytest (scrierea testelor cu `assert` si `capsys`): https://docs.pytest.org/en/stable/getting-started.html
* Ghid Pytest (Tutorialspoint): https://www.tutorialspoint.com/pytest/index.htm
* Asistenta AI pentru verificarea sintaxei si structurarea documentatiei: \[https://share.gemini.google/iF4ZKiIXVIjn\]