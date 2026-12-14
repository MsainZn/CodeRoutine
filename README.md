# CodeRoutine, a habit tracker for programming practice

CodeRoutine is a small command-line habit tracker written in Python. It is aimed at computer-science students and self-taught programmers who want to build regular practice habits such as *"solve one exercise independently every day"* or *"refactor an older solution every week"*. It can track any other daily or weekly habit as well.

It saves your progress in a local SQLite database.

---

## Contents

1. [Requirements](#1-requirements)
2. [Installation (macOS)](#2-installation)
3. [Running the app](#3-running-the-app)
4. [How to use it (all menu options)](#4-how-to-use-it)
5. [Predefined habits and example data](#5-predefined-habits-and-example-data)
6. [How streaks are counted](#6-how-streaks-are-counted)
7. [Unit tests](#7-unit-tests)
8. [Design and project structure](#8-design-and-project-structure)
9. [Classes, properties and functions](#9-classes-properties-and-functions) ([lookup by module](#function-reference-by-module))
10. [Using the modules from Python](#10-using-the-modules-from-python)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Requirements

| What | Version | Notes |
|---|---|---|
| Python | **3.7 or newer** | All 42 tests passed on macOS with Python 3.9, 3.10, 3.11, 3.12, 3.13 and 3.15. |
| SQLite | built into Python (`sqlite3` module) | No database server is needed. |
| Third-party packages | None required | `requirements.txt` lists no required package. It names just the optional `coverage` tool, which is needed to measure test coverage. |

### Standard-library modules (installed with Python)

| Module | Purpose |
|---|---|
| `sqlite3` | Database storage using Python's built-in SQLite support |
| `datetime` | Creation and completion timestamps |
| `calendar` | Number of days in a month for the monthly report |
| `functools` | `reduce()` for streak calculations |
| `dataclasses` | The `Habit` class |
| `typing` | Type hints |
| `pathlib` | Path to the database file |
| `argparse` | The `--db` command-line option |
| `unittest` | Test suite, together with `unittest.mock`, `tempfile`, `io` and `copy` |

## 2. Installation

Use macOS Terminal or choose **Terminal > New Terminal** in VS Code.

**Step 1. Install Python 3** (skip this step if `python3 --version` already shows 3.7 or newer).

* Download the macOS installer from <https://www.python.org/downloads/macos/>, open the `.pkg` file and follow the steps, **or**
* with Homebrew, run `brew install python`

Check the installation:

```bash
python3 --version
```

**Step 2. Get the code.** Either clone the repository

```bash
git clone https://github.com/msainzn/coderoutine.git
cd coderoutine
```

or click **Code > Download ZIP** on GitHub, unzip it and open Terminal in the unzipped folder (the one containing `src/` and `tests/`), for example with `cd ~/Downloads/coderoutine-main`.

**Step 3. Set up the project environment.** In the project folder, create `.venv` once and activate it:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Use `.venv` for all commands below, including tests and optional package installs. Run `source .venv/bin/activate` in each new terminal. In VS Code, choose `.venv/bin/python` under **Python: Select Interpreter**.

**Step 4. Check that SQLite is available:**

```bash
python3 -c "import sqlite3, sys; print(sys.version); print('SQLite', sqlite3.sqlite_version)"
```

## 3. Running the app

```bash
python3 -m src.main
```

* On the **first start** the app creates `data/coderoutine.sqlite3` and adds the **5 predefined habits with 4 weeks of example data**.
* To open an existing database, pass its path with `--db`. For example, use `python3 -m src.main --db coderoutine.sqlite3` if your database is still in the project root.
* To start completely fresh, close the app and delete `data/coderoutine.sqlite3`.
* `python3 -m src.main --help` shows the command-line options.

```text
=== CodeRoutine - programming habit tracker ===
 1  Create a habit               6  List daily or weekly habits
 2  List all habits              7  Streaks of one habit
 3  Check off a habit            8  Longest streak of all habits
 4  Delete a habit               9  Struggle report for a month
 5  Show a habit's history       0  Exit
Choose an option:
```

Type a number and press **Enter**. You can also quit with Ctrl+C.

| Option | Menu item | What it does | Example |
|---|---|---|---|
| 1 | Create a habit | Name a habit and choose a daily or weekly schedule. | Create “Practise SQL queries” as a weekly habit. |
| 2 | List all habits | Show every habit, its check-off count and its current and best streaks. | See all six habits, including the new SQL habit. |
| 3 | Check off a habit | Record a completion for now or an earlier time. | Select habit `6` and press **Enter** to record a completion now. |
| 4 | Delete a habit | Permanently remove a habit and its history after you confirm. | Select habit `6` and type `YES` to delete it. |
| 5 | Show a habit's history | Show when the habit was created and the date and time of every check-off. | View all four check-offs for “Refactor an older solution”. |
| 6 | List daily or weekly habits | Show only habits with the selected schedule. | Choose `2` to list only weekly habits. |
| 7 | Streaks of one habit | Show the current and longest streaks for a selected habit. | See that habit `2` has a best streak of 14 days. |
| 8 | Longest streak of all habits | Show which habits hold the longest streak, including ties. | Find the overall record of 28 days for “Solve an exercise independently”. |
| 9 | Struggle report for a month | Rank habits by completion rate for a past month, lowest first. | Enter `2021-02` to see which habit had the lowest completion rate (50%). |
| 0 | Exit | Close the app. Changes are already saved. | Enter `0` to return to the terminal. |

## 4. How to use it

These examples follow one session with the five predefined habits. Your IDs and dates may differ. The transcripts omit the list of available habits before each `Habit ID` prompt.

### Create a habit (option 1)

The app assigns an ID to each habit. Use that ID to select it later.

```text
Choose an option: 1
Task name: Practise SQL queries
Periodicity - 1 daily, 2 weekly: 2
Created habit 6. Practise SQL queries (weekly). Check it off with option 3.
```

### List all habits (option 2)

The five sample habits have a current streak of zero because their last check-offs were in February 2021.

```text
Choose an option: 2
 ID  Habit                                 Period  Created      Done  Current  Best
  1  Solve an exercise independently       daily   2021-02-01     28        0    28
  2  Explain a concept in your own words   daily   2021-02-01     27        0    14
  3  Review earlier code                   daily   2021-02-01     15        0     1
  4  Refactor an older solution            weekly  2021-02-01      4        0     4
  5  Revisit and fix a previous error      weekly  2021-02-01      3        0     2
  6  Practise SQL queries                  weekly  2026-12-09      0        0     0
Current/Best = streak length in days (daily) or weeks (weekly).
```

### Check off a habit (option 3)

Press **Enter** for the current time, or enter a date such as `2026-12-09` with an optional time. The app rejects future times and times before the habit was created. Multiple check-offs in the same day or week count once towards the streak.

```text
Choose an option: 3
Habit ID: 6
Completed when? Enter = now, or YYYY-MM-DD [HH:MM]: 
Checked off 'Practise SQL queries' at 2026-12-09 23:19. Current streak: 1 week.
```

### Delete a habit (option 4)

Type `YES` in capital letters to delete the habit and its history permanently. Any other answer cancels the deletion.

```text
Choose an option: 4
Habit ID: 6
Delete 'Practise SQL queries' and its history? Type YES to confirm: YES
Deleted.
```

### Show a habit's history (option 5)

Each entry shows the date, time and weekday of a check-off.

```text
Choose an option: 5
Habit ID: 4
'Refactor an older solution' (weekly), created 2021-02-01 08:00, 4 check-offs:
  2021-02-04 18:00  (Thursday)
  2021-02-11 18:00  (Thursday)
  2021-02-18 18:00  (Thursday)
  2021-02-25 18:00  (Thursday)
```

### List daily or weekly habits (option 6)

Choose `1` for daily habits or `2` for weekly habits.

```text
Choose an option: 6
Periodicity - 1 daily, 2 weekly: 2
 ID  Habit                                 Period  Created      Done  Current  Best
  4  Refactor an older solution            weekly  2021-02-01      4        0     4
  5  Revisit and fix a previous error      weekly  2021-02-01      3        0     2
Current/Best = streak length in days (daily) or weeks (weekly).
```

### Streaks of one habit (option 7)

The longest streak is the personal record for that habit. The current streak can be zero even when the record is much higher.

```text
Choose an option: 7
Habit ID: 2
'Explain a concept in your own words': longest streak 14 days, current streak 0 days.
```

### Longest streak of all habits (option 8)

If several habits share the longest streak, the app lists them all.

```text
Choose an option: 8
Longest streak of all habits: 'Solve an exercise independently' with 28 days.
```

### Struggle report for a month (option 9)

Enter a finished month in `YYYY-MM` format or press **Enter** for the previous month. The report ranks habits from lowest to highest completion rate.

```text
Choose an option: 9
Month YYYY-MM [Enter = 2026-11]: 2021-02
Completion in February 2021 (most struggled-with first)
  14/28   50.0%  Review earlier code (daily)
   3/4    75.0%  Revisit and fix a previous error (weekly)
  27/28   96.4%  Explain a concept in your own words (daily)
  28/28  100.0%  Solve an exercise independently (daily)
   4/4   100.0%  Refactor an older solution (weekly)
Struggled most with: Review earlier code
```

### Exit (option 0)

```text
Choose an option: 0
Goodbye. All changes are saved.
```

## 5. Predefined habits and example data

Five habits (3 daily, 2 weekly) come with tracking data for the four full weeks **Monday 1 to Sunday 28 February 2021** (77 check-offs). The data is defined in `src/sample_data.py`, loaded into the database on first start and used as the **test fixture**, so the correct answers are known:

| # | Habit | Periodicity | Example pattern | Longest streak | Feb 2021 |
|---|---|---|---|---:|---:|
| 1 | Solve an exercise independently | daily | every day | 28 days | 28/28 |
| 2 | Explain a concept in your own words | daily | every day except 15 Feb | 14 days | 27/28 |
| 3 | Review earlier code | daily | odd dates only (+ a second check-off on 1 Feb) | 1 day | 14/28 |
| 4 | Refactor an older solution | weekly | every week | 4 weeks | 4/4 |
| 5 | Revisit and fix a previous error | weekly | weeks 1, 2 and 4 | 2 weeks | 3/4 |

## 6. How streaks are counted

* A **daily** period is a local calendar day; a **weekly** period is a Monday-to-Sunday week.
* A period is **successful** if the habit was checked off at least once in it; extra check-offs in the same period do not count twice.
* If a period passes without a check-off, the habit is **broken** and the streak ends.
* A **streak** of *x* is *x* successful periods in a row. The **longest streak** is the best run ever; the **current streak** is the run that is still alive. The current day/week is not over yet, so it does not break a streak until it ends.
* Option 8 compares the number of periods, so "4 days" and "4 weeks" tie; the unit is always printed.
* Monthly report: a daily habit is due on every day of the month from its creation date; a weekly habit is due in every week whose Sunday lies in that month (weeks that began before the habit existed are not due).

## 7. Unit tests

### 7.1 Running the tests

Run the built-in `unittest` commands from the project root with `.venv` active.

| Goal | Command |
|---|---|
| Run all 42 tests | `python3 -m unittest discover -s tests -v` |
| Run one file | `python3 -m unittest tests.test_habit -v` |
| Run one group (class) | `python3 -m unittest tests.test_analytics.LongestStreakTests -v` |
| Run one test | `python3 -m unittest tests.test_analytics.LongestStreakTests.test_leap_day -v` |

### 7.2 Expected result

With `-v`, each passing test prints its name, a description and `ok`. The elapsed time varies.

```text
test_leap_day (test_analytics.LongestStreakTests.test_leap_day)
28 Feb, 29 Feb and 1 Mar 2020 form one streak of 3 days. ... ok
...
----------------------------------------------------------------------
Ran 42 tests in 0.05s

OK
```

For a failure or error, check the test name and traceback.

### 7.3 What is tested

| File | Tests | What is checked |
|---|---:|---|
| `tests/test_habit.py` | 9 | A new `Habit` gets a cleaned name, a valid periodicity and a creation time. A blank name or an unknown periodicity is rejected. Check-offs are stored and cannot lie before the creation date. |
| `tests/test_storage.py` | 7 | Habits and check-offs are saved in SQLite, the database is closed and opened again and the data is still there. Deleting removes only the chosen habit and its history. A failed write leaves no half-saved data. |
| `tests/test_analytics.py` | 21 | The four required analyses (list all habits, filter by periodicity, longest streak of all habits, longest streak of one habit) on the four week example data, whose answers are known in advance (section 5). Current streaks, the monthly struggle report, the turn of the year, a leap day, two check-offs on one day, ties, and that no function changes its input. |
| `tests/test_menu.py` | 5 | Complete sessions of the menu. `input()` is replaced by a fixed list of answers, so creating, checking off, analysing and deleting habits and wrong input are all tested without typing. |

The tests never use `data/coderoutine.sqlite3`. They work with an in-memory database or with a temporary folder that is deleted afterwards.

### 7.4 Test coverage (optional)

To measure which lines the tests execute, run these commands in the same environment.

```bash
python3 -m pip install -r requirements.txt
mkdir -p tmp
python3 -m coverage run -m unittest discover -s tests
python3 -m coverage report
```

Coverage measures `src/` and saves its data in `tmp/.coverage`.

The tests cover 94% of the application overall (283 statements, 16 not run), including 89% of `main.py` and 100% of `habit.py`, `storage.py`, `analytics.py` and `sample_data.py`. The lines of `main.py` that are not run are mainly the start of the program from the command line, which is tried by hand.

## 8. Design and project structure

```text
coderoutine/
├── src/               application code
│   ├── __init__.py
│   ├── main.py        command-line menu
│   ├── habit.py       Habit class
│   ├── storage.py     SQLite storage
│   ├── analytics.py   streaks and reports
│   └── sample_data.py predefined habits and test data
├── tests/             unit and end-to-end tests
├── figures/           project diagrams
├── data/              saved habits (created on first run)
├── tmp/               disposable coverage files
├── .coveragerc        coverage settings
├── .gitignore
├── requirements.txt   optional coverage tool
└── README.md
```

Git ignores `data/`, `tmp/`, `.venv/` and Python caches. You can delete `tmp/` after testing. Keep `data/` to preserve your habits.

View the [component diagram](figures/component.png), [class diagram](figures/classes.png) and [menu flow](figures/flow.png).

```mermaid
flowchart LR
    U([User]) -->|types menu option| CLI[main.py<br/>CLI menu]
    CLI -->|create / check off / delete| S[storage.py<br/>HabitStore]
    S <-->|SQL| DB[(data/coderoutine.sqlite3)]
    S -->|Habit objects| CLI
    CLI -->|list of Habit objects| A[analytics.py<br/>pure functions]
    A -->|results| CLI
    H[habit.py<br/>Habit class] -.used by.- S
    H -.used by.- A
    SD[sample_data.py] -->|first start| S
```

```mermaid
classDiagram
    class Habit {
        +str name
        +str periodicity
        +datetime created_at
        +Optional~int~ id
        +list~datetime~ completions
        +str period_unit
        +complete(Optional~datetime~ when) datetime
    }
    class HabitStore {
        -Connection _db
        +add(Habit habit) Habit
        +load_all() list~Habit~
        +check_off(Habit habit, Optional~datetime~ when) datetime
        +delete(int habit_id) bool
        +is_empty() bool
        +close() None
    }
    HabitStore ..> Habit : saves / creates
```

**Why this design?**

Daily and weekly habits share one class because only the period length changes. `HabitStore` keeps the SQL in one place. SQLite supports atomic writes and links each row in `completions` to a row in `habits` by ID. Deleting a habit removes its check-offs through `ON DELETE CASCADE`.

The menu uses `input()` and handles display. The pure analytics functions use `map`, `filter`, `sorted`, comprehensions and `reduce` on Python objects. This lets the tests check streaks and reports without a database.

## 9. Classes, properties and functions

### Function reference by module

See also the [module, call and result table](#module-calls-and-results) in section 10.

| Source file | Typed reference | Functions, methods and properties |
|---|---|---|
| [src/habit.py](src/habit.py) | [Habit](#habit) | `period_unit`, `complete` |
| [src/storage.py](src/storage.py) | [HabitStore](#habitstore) | `close`, `is_empty`, `add`, `load_all`, `check_off`, `delete` |
| [src/analytics.py](src/analytics.py) | [Analytics](#analytics) | `list_habits`, `filter_by_periodicity`, `period_length`, `period_start`, `completed_periods`, `streak_lengths`, `longest_streak`, `current_streak`, `longest_streak_overall`, `monthly_counts`, `completion_rate`, `struggle_ranking`, `extend_or_restart` |
| [src/sample_data.py](src/sample_data.py) | [Example data](#example-data) | `predefined_habits` |
| [src/main.py](src/main.py) | [Command-line menu](#command-line-menu) | `ask_periodicity`, `ask_habit`, `ask_completion_time`, `ask_month`, `plural`, `print_table`, `print_struggle_report`, `handle`, `run`, `main` |

`Optional[T]` means a value of type `T` or `None`. `Iterable[Habit]` accepts any sequence or iterator of habits. Instance methods use the object before the dot as `self`. The types for `db_path` and the arguments to `__exit__` are inferred from how the code uses them.

From the project root, start `python3` and run this setup. Each example assumes this initial state. The database stays in memory, so you can repeat the setup without changing your saved habits. The `#` comments show the Python shell result or printed output. For longer terminal reports, the comment identifies the last line.

```python
from datetime import date, datetime
from src import analytics as a, main as cli
from src.habit import Habit
from src.storage import HabitStore
from src.sample_data import predefined_habits

day = date(2021, 2, 28)
stamp = datetime(2021, 2, 28, 18)
store = HabitStore(":memory:")
habits = [store.add(item) for item in predefined_habits()]
habit = habits[0]
```

### Habit

`Habit` is a dataclass. Its constructor accepts the five stored fields below in order. Only `name` and `periodicity` are required. In the signature, `...` marks a fresh default created for each habit.

| Field or property | Kind | Type | Meaning and default | Example |
|---|---|---|---|---|
| `name` | Stored instance attribute | `str` | Task description with surrounding spaces removed. | `habit.name  # 'Solve an exercise independently'` |
| `periodicity` | Stored instance attribute | `str` | Schedule, stored as `"daily"` or `"weekly"`. | `habit.periodicity  # 'daily'` |
| `created_at` | Stored instance attribute | `datetime` | Local creation time. Defaults to now. | `habit.created_at.date()  # datetime.date(2021, 2, 1)` |
| `id` | Stored instance attribute | `Optional[int]` | Database key. Defaults to `None` until the store assigns an ID. | `habit.id  # 1` |
| `completions` | Stored instance attribute | `List[datetime]` | Check-off timestamps. Each habit gets its own empty list by default. | `len(habit.completions)  # 28` |
| `period_unit` | Calculated property (`@property`, derived from `periodicity`) | `str` | Read-only unit, `"day"` or `"week"`. | `habit.period_unit  # 'day'` |

| Constructor or method | Kind | Returns | Purpose | Example |
|---|---|---|---|---|
| `Habit(name: str, periodicity: str, created_at: datetime = ..., id: Optional[int] = None, completions: List[datetime] = ...)` | Constructor | `Habit` | Creates a habit using the defaults above for omitted fields. The generated `__init__` returns `None` internally. | `Habit("Read", "daily").period_unit  # 'day'` |
| `__post_init__()` | Special method | `None` | Runs automatically after initialisation. Normalises the inputs and raises `ValueError` for a blank name or invalid schedule. | `Habit(" Read ", "WEEKLY").periodicity  # 'weekly'` |
| `complete(when: Optional[datetime] = None)` | Instance method | `datetime` | Appends a check-off in memory and returns its time. Defaults to now and rejects times before creation. | `habit.complete(stamp)  # datetime.datetime(2021, 2, 28, 18, 0)` |
| `__str__()` | Special method | `str` | Formats the ID, name and schedule for the menu. | `str(habit)  # '1. Solve an exercise independently (daily)'` |

### HabitStore

Use `store.check_off()` for a saved habit. It calls `habit.complete()`, writes the timestamp to SQLite and removes the new entry from memory if the write fails.

| Attribute | Kind | Type | Purpose | Example |
|---|---|---|---|---|
| `_db` | Private instance attribute | `sqlite3.Connection` | Private connection used by the store methods. | `type(store._db)  # <class 'sqlite3.Connection'>` |

| Constructor or method | Kind | Returns | Purpose | Example |
|---|---|---|---|---|
| `HabitStore(path: Union[str, Path])` | Constructor | `HabitStore` | Opens a file or in-memory database. Its `__init__` enables foreign keys, creates missing tables and returns `None`. | `with HabitStore(":memory:") as db: print(db.is_empty())  # True` |
| `add(habit: Habit)` | Instance method | `Habit` | Saves the habit and existing check-offs in one transaction, assigns its ID and returns the same object. | `store.add(Habit("Read", "daily")).id  # 6` |
| `load_all()` | Instance method | `List[Habit]` | Loads habits in ID order with check-offs sorted by time. | `[h.id for h in store.load_all()]  # [1, 2, 3, 4, 5]` |
| `check_off(habit: Habit, when: Optional[datetime] = None)` | Instance method | `datetime` | Saves one check-off and returns its timestamp. Defaults to now. | `store.check_off(habit, stamp)  # datetime.datetime(2021, 2, 28, 18, 0)` |
| `delete(habit_id: int)` | Instance method | `bool` | Deletes the habit and its history. Returns `True` if the ID existed. | `store.delete(habit.id)  # True` |
| `is_empty()` | Instance method | `bool` | Checks whether the database contains zero habits. | `store.is_empty()  # False` |
| `close()` | Instance method | `None` | Closes the connection. Call this after trying the examples. | `print(store.close())  # None` |
| `__enter__()` | Special method | `HabitStore` | Supplies the open store at the start of a `with` block. | `with HabitStore(":memory:") as db: print(db.is_empty())  # True` |
| `__exit__(*exc_info)`<br>Positional inputs in order<br>`Optional[Type[BaseException]]`<br>`Optional[BaseException]`<br>`Optional[TracebackType]` | Special method | `None` | Closes the store. Python passes three `None` values on success, or the exception type, value and traceback on failure. | `with HabitStore(":memory:") as db: pass  # No output. The store closes.` |

### Analytics

These functions read the supplied habits without modifying them. Section 6 explains the counting rules.

| Function and inputs | Kind | Returns | Meaning | Example |
|---|---|---|---|---|
| `list_habits(habits: Iterable[Habit])` | Function | `List[Habit]` | New list in input order. | `[h.id for h in a.list_habits(habits)]  # [1, 2, 3, 4, 5]` |
| `filter_by_periodicity(habits: Iterable[Habit], periodicity: str)` | Function | `List[Habit]` | Habits matching the schedule. | `[h.id for h in a.filter_by_periodicity(habits, "weekly")]  # [4, 5]` |
| `period_length(periodicity: str)` | Function | `timedelta` | Duration of one period. | `a.period_length("weekly").days  # 7` |
| `period_start(day: date, periodicity: str)` | Function | `date` | The day itself or the Monday of its week. | `a.period_start(day, "weekly")  # datetime.date(2021, 2, 22)` |
| `completed_periods(habit: Habit)` | Function | `Set[date]` | Unique start dates of completed periods. | `len(a.completed_periods(habit))  # 28` |
| `streak_lengths(habit: Habit)` | Function | `Tuple[int, ...]` | All run lengths, oldest first. | `a.streak_lengths(habits[1])  # (14, 13)` |
| `longest_streak(habit: Habit)` | Function | `int` | Best run, or zero for an empty history. | `a.longest_streak(habit)  # 28` |
| `current_streak(habit: Habit, today: date)` | Function | `int` | Length of the run still active on the supplied date. | `a.current_streak(habits[3], day)  # 4` |
| `longest_streak_overall(habits: Iterable[Habit])` | Function | `List[Tuple[Habit, int]]` | All record holders as `(habit, length)` pairs. Empty if there are no check-offs. | `[(h.name, n) for h, n in a.longest_streak_overall(habits)]  # [('Solve an exercise independently', 28)]` |
| `monthly_counts(habit: Habit, month: date)` | Function | `Tuple[int, int]` | Completed and due periods for the month containing the date. | `a.monthly_counts(habits[2], day)  # (14, 28)` |
| `completion_rate(completed: int, expected: int)` | Function | `float` | Fraction completed. Positive infinity places habits with zero due periods last. | `a.completion_rate(3, 4)  # 0.75` |
| `struggle_ranking(habits: Iterable[Habit], month: date)` | Function | `List[Tuple[Habit, int, int]]` | Rows of `(habit, completed, due)`, lowest rate first. Ties keep input order. | `[(h.id, done, due) for h, done, due in a.struggle_ranking(habits, day)]  # [(3, 14, 28), (5, 3, 4), (2, 27, 28), (1, 28, 28), (4, 4, 4)]` |

Only `streak_lengths()` can call this nested helper directly. The example uses a one-day period.

| Helper and inputs | Kind | Returns | Purpose | Example |
|---|---|---|---|---|
| `extend_or_restart(runs: Tuple[int, ...], pair: Tuple[date, date])` | Nested function | `Tuple[int, ...]` | Extends the last streak for adjacent periods or starts a new one after a gap. | `extend_or_restart((2,), (date(2021, 2, 2), date(2021, 2, 4)))  # (2, 1)` |

### Example data

| Function and inputs | Kind | Returns | Purpose | Example |
|---|---|---|---|---|
| `predefined_habits()` | Function | `List[Habit]` | Builds fresh, unsaved copies of the five habits in section 5. | `len(predefined_habits())  # 5` |

### Command-line menu

For the interactive examples, enter `1` for the schedule or habit ID, press Enter for the default time or month, and choose `0` to exit the menu.

| Function and inputs | Kind | Returns | Purpose | Example |
|---|---|---|---|---|
| `main()` | Function | `None` | Reads `--db` and requests sample data for a new file. | `python3 -m src.main --db ":memory:"  # Last message: Goodbye. All changes are saved.` in Terminal |
| `run(db_path: Union[str, Path], add_examples: bool = False)` | Function | `None` | Opens the store, optionally adds examples and loops until exit. | `cli.run(":memory:", add_examples=True)  # Last line: Goodbye. All changes are saved.` |
| `handle(store: HabitStore, choice: str, now: Optional[datetime] = None)` | Function | `None` | Loads saved habits and runs one menu action. | `cli.handle(store, "2", stamp)  # Last line: Current/Best = streak length in days (daily) or weeks (weekly).` |
| `ask_periodicity()` | Function | `str` | Converts a number or schedule name to `"daily"` or `"weekly"`. | `cli.ask_periodicity()  # 'daily'` |
| `ask_habit(habits: List[Habit])` | Function | `Habit` | Returns the habit selected by ID. | `cli.ask_habit(store.load_all()).name  # 'Solve an exercise independently'` |
| `ask_completion_time(now: datetime)` | Function | `datetime` | Enter uses the supplied time. A date alone means noon. Rejects future times. | `cli.ask_completion_time(stamp)  # datetime.datetime(2021, 2, 28, 18, 0)` |
| `ask_month(today: date)` | Function | `date` | First day of a finished month. Enter selects the previous month. | `cli.ask_month(day)  # datetime.date(2021, 1, 1)` |
| `plural(count: int, unit: str)` | Function | `str` | Formats a count with its unit. | `cli.plural(2, "week")  # '2 weeks'` |
| `print_table(habits: List[Habit], today: date)` | Function | `None` | Prints details, check-off counts and streaks for habits with assigned IDs. | `cli.print_table(store.load_all(), day)  # Last line: Current/Best = streak length in days (daily) or weeks (weekly).` |
| `print_struggle_report(habits: List[Habit], month: date)` | Function | `None` | Prints monthly rates and names every habit tied for the lowest rate among those due. | `cli.print_struggle_report(store.load_all(), day)  # Last line: Struggled most with: Review earlier code` |

<details>
<summary>Full output for the habit list and monthly report</summary>

Use the section 9 setup. Menu option 2 with `stamp` prints the same habit list as the first call.

```python
cli.print_table(store.load_all(), day)
#  ID  Habit                                 Period  Created      Done  Current  Best
#   1  Solve an exercise independently       daily   2021-02-01     28       28    28
#   2  Explain a concept in your own words   daily   2021-02-01     27       13    14
#   3  Review earlier code                   daily   2021-02-01     15        1     1
#   4  Refactor an older solution            weekly  2021-02-01      4        4     4
#   5  Revisit and fix a previous error      weekly  2021-02-01      3        1     2
# Current/Best = streak length in days (daily) or weeks (weekly).

cli.print_struggle_report(store.load_all(), day)
# Completion in February 2021 (most struggled-with first)
#   14/28   50.0%  Review earlier code (daily)
#    3/4    75.0%  Revisit and fix a previous error (weekly)
#   27/28   96.4%  Explain a concept in your own words (daily)
#   28/28  100.0%  Solve an exercise independently (daily)
#    4/4   100.0%  Refactor an older solution (weekly)
# Struggled most with: Review earlier code
```

</details>

## 10. Using the modules from Python

### Try the commands in a Python shell

With `.venv` active, run `python3` from the project root. Paste the following examples in order. The comments show the printed output. For lists of habits, the examples print names so you can see the results without every check-off timestamp.

```python
from datetime import date, datetime
from src.habit import Habit
from src.storage import HabitStore
from src import analytics
from src.sample_data import predefined_habits

# Analyse the example data without a database
habits = predefined_habits()
for h in analytics.list_habits(habits):
    print(h.name)

# Solve an exercise independently
# Explain a concept in your own words
# Review earlier code
# Refactor an older solution
# Revisit and fix a previous error

weekly = analytics.filter_by_periodicity(habits, "weekly")
print([h.name for h in weekly])
# ['Refactor an older solution', 'Revisit and fix a previous error']

print(analytics.longest_streak(habits[1]))  # 14

leaders = analytics.longest_streak_overall(habits)
print([(h.name, length) for h, length in leaders])
# [('Solve an exercise independently', 28)]

print(analytics.current_streak(habits[3], date(2021, 3, 3)))  # 4
print(analytics.struggle_ranking(habits, date(2021, 2, 1))[0][0].name)
# Review earlier code
```

Create, save, check off, reload and delete a habit in a temporary database. The fixed times make the output reproducible. In the Python shell, press Enter on a blank line to finish the `with` block.

```python
with HabitStore(":memory:") as store:
    habit = store.add(Habit("Practise SQL", "weekly", created_at=datetime(2021, 2, 1, 9)))
    print(habit)                                              # 1. Practise SQL (weekly)
    print(store.check_off(habit, datetime(2021, 2, 4, 18)))   # 2021-02-04 18:00:00
    print(store.load_all())
    # [Habit(name='Practise SQL', periodicity='weekly', created_at=datetime.datetime(2021, 2, 1, 9, 0), id=1, completions=[datetime.datetime(2021, 2, 4, 18, 0)])]
    print(store.delete(habit.id))                             # True
    print(store.load_all())                                   # []
```

### Calculate a streak from saved check-offs

This example creates a weekly habit, records two check-offs and calculates the streak from the saved history. The temporary database closes automatically at the end of the block.

```python
from datetime import datetime
from src import analytics
from src.habit import Habit
from src.storage import HabitStore

with HabitStore(":memory:") as store:
    habit = store.add(Habit("Practise SQL", "weekly", created_at=datetime(2021, 2, 1)))
    print(store.check_off(habit, datetime(2021, 2, 4, 18)))   # 2021-02-04 18:00:00
    print(store.check_off(habit, datetime(2021, 2, 11, 18)))  # 2021-02-11 18:00:00
    saved = store.load_all()[0]
    print(saved.name, analytics.longest_streak(saved))  # Practise SQL 2
    print(store.delete(saved.id))  # True
```

### Module calls and results

Use the [section 9 setup](#function-reference-by-module) before trying these rows. It assigns IDs 1 to 5 in the order shown in section 5. Each row starts from that setup. For `run`, enter `0` to exit.

| Module | Call and input types | Kind | Return type and effect | Example and result |
|---|---|---|---|---|
| [`src.habit`](src/habit.py) | `Habit(name: str, periodicity: str, created_at: datetime = ..., id: Optional[int] = None, completions: List[datetime] = ...)` | Constructor | `Habit` — Creates a habit using the defaults above for omitted fields. The generated `__init__` returns `None` internally. | `Habit("Read", "daily").period_unit  # 'day'` |
| [`src.habit`](src/habit.py) | `habit.complete(when: Optional[datetime] = None)` | Instance method | `datetime` — Appends a check-off in memory and returns its time. Defaults to now and rejects times before creation. | `habit.complete(stamp)  # datetime.datetime(2021, 2, 28, 18, 0)` |
| [`src.habit`](src/habit.py) | `habit.period_unit` | Calculated property (`@property`, derived from `periodicity`) | `str` — Read-only unit, `"day"` or `"week"`. | `habit.period_unit  # 'day'` |
| [`src.storage`](src/storage.py) | `HabitStore(path: Union[str, Path])` | Constructor | `HabitStore` — Opens a file or in-memory database. Its `__init__` enables foreign keys, creates missing tables and returns `None`. | `with HabitStore(":memory:") as db: print(db.is_empty())  # True` |
| [`src.storage`](src/storage.py) | `store.add(habit: Habit)` | Instance method | `Habit` — Saves the habit and existing check-offs in one transaction, assigns its ID and returns the same object. | `store.add(Habit("Read", "daily")).id  # 6` |
| [`src.storage`](src/storage.py) | `store.load_all()` | Instance method | `List[Habit]` — Loads habits in ID order with check-offs sorted by time. | `[h.id for h in store.load_all()]  # [1, 2, 3, 4, 5]` |
| [`src.storage`](src/storage.py) | `store.check_off(habit: Habit, when: Optional[datetime] = None)` | Instance method | `datetime` — Saves one check-off and returns its timestamp. Defaults to now. | `store.check_off(habit, stamp)  # datetime.datetime(2021, 2, 28, 18, 0)` |
| [`src.storage`](src/storage.py) | `store.delete(habit_id: int)` | Instance method | `bool` — Deletes the habit and its history. Returns `True` if the ID existed. | `store.delete(habit.id)  # True` |
| [`src.analytics`](src/analytics.py) | `list_habits(habits: Iterable[Habit])` | Function | `List[Habit]` — New list in input order. | `[h.id for h in a.list_habits(habits)]  # [1, 2, 3, 4, 5]` |
| [`src.analytics`](src/analytics.py) | `filter_by_periodicity(habits: Iterable[Habit], periodicity: str)` | Function | `List[Habit]` — Habits matching the schedule. | `[h.id for h in a.filter_by_periodicity(habits, "weekly")]  # [4, 5]` |
| [`src.analytics`](src/analytics.py) | `longest_streak(habit: Habit)` | Function | `int` — Best run, or zero for an empty history. | `a.longest_streak(habit)  # 28` |
| [`src.analytics`](src/analytics.py) | `longest_streak_overall(habits: Iterable[Habit])` | Function | `List[Tuple[Habit, int]]` — All record holders as `(habit, length)` pairs. Empty if there are no check-offs. | `[(h.name, n) for h, n in a.longest_streak_overall(habits)]  # [('Solve an exercise independently', 28)]` |
| [`src.analytics`](src/analytics.py) | `current_streak(habit: Habit, today: date)` | Function | `int` — Length of the run still active on the supplied date. | `a.current_streak(habits[3], day)  # 4` |
| [`src.analytics`](src/analytics.py) | `streak_lengths(habit: Habit)` | Function | `Tuple[int, ...]` — All run lengths, oldest first. | `a.streak_lengths(habits[1])  # (14, 13)` |
| [`src.analytics`](src/analytics.py) | `monthly_counts(habit: Habit, month: date)` | Function | `Tuple[int, int]` — Completed and due periods for the month containing the date. | `a.monthly_counts(habits[2], day)  # (14, 28)` |
| [`src.analytics`](src/analytics.py) | `struggle_ranking(habits: Iterable[Habit], month: date)` | Function | `List[Tuple[Habit, int, int]]` — Rows of `(habit, completed, due)`, lowest rate first. Ties keep input order. | `[(h.id, done, due) for h, done, due in a.struggle_ranking(habits, day)]  # [(3, 14, 28), (5, 3, 4), (2, 27, 28), (1, 28, 28), (4, 4, 4)]` |
| [`src.sample_data`](src/sample_data.py) | `predefined_habits()` | Function | `List[Habit]` — Builds fresh, unsaved copies of the five habits in section 5. | `len(predefined_habits())  # 5` |
| [`src.main`](src/main.py) | `run(db_path: Union[str, Path], add_examples: bool = False)` | Function | `None` — Opens the store, optionally adds examples and loops until exit. | `cli.run(":memory:", add_examples=True)  # Last line: Goodbye. All changes are saved.` |

For individual calls, see the [function reference by module](#function-reference-by-module). Use `help(analytics)` in Python or `python3 -m pydoc src.analytics` in Terminal to read the docstrings.

## 11. Troubleshooting

| Problem | Solution |
|---|---|
| `command not found: python3` | Install Python as in section 2, then close and reopen Terminal. |
| macOS asks to install the "command line developer tools" | Click Install, or install Python from python.org instead (section 2). |
| `ModuleNotFoundError: No module named 'src'` | Run `python3 -m src.main` from the project root, which contains `src/` and `tests/`. |
| `Ran 0 tests` | Run from the project folder and keep the `-s tests` part. |
| `Cannot open the database` | Unzip the project first and run it from a folder where you can write files. |
| I want to remove the example habits | Delete them with option 4, or start with a new file: `python3 -m src.main --db data/fresh.sqlite3` and delete the five examples there. |

---