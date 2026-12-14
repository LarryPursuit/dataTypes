# World Cup 2018: Wins vs. Population

A beginner-friendly Python data lab. We take two raw data files, clean them up,
and combine them into one tidy dictionary that answers a simple question:

> For every country in the 2018 FIFA World Cup, how many games did it win,
> and how many people live there?

The finished result looks like this:

```python
{
  'Argentina': {'wins': 1, 'population': 44494502},
  'Australia': {'wins': 0, 'population': 24982688},
  ...
  'Uruguay':   {'wins': 4, 'population': 3449299}
}
```

With data in this shape, an analyst could later ask questions like
*"Do bigger countries win more World Cup games?"*

---

## What's in this folder

| File | What it is |
|------|------------|
| `data_types_lab.ipynb` | The Jupyter notebook where all the code lives |
| `world_cup_2018.json` | Every match from the 2018 World Cup (teams, scores, goals, stadiums) |
| `country_populations.csv` | Population of every country for each year from 1960 to 2018 |
| `images/` | Pictures used inside the notebook |

### Two file formats

- **JSON** stores data as nested "boxes inside boxes", just like Python
  dictionaries and lists. Our World Cup file is a dictionary that holds a list
  of *rounds*, each round holds a list of *matches*, and each match holds the
  two teams and their scores.
- **CSV** ("comma-separated values") is a spreadsheet saved as plain text.
  Each line is one row: country name, country code, year, population.

---

## How to run it

1. Install Jupyter (only needed once):

   ```bash
   pip install jupyterlab
   ```

2. Open the notebook from this folder:

   ```bash
   jupyter lab data_types_lab.ipynb
   ```

3. In the menu, choose **Run → Run All Cells**. Every `assert` check should
   pass with no errors.

---

## What we did, step by step

### 1. Load the data

We opened each file with a `with open(...)` block (a *context manager*, which
closes the file for us automatically).

- `json.load(file)` turned the JSON text into a Python **dictionary**.
- `csv.DictReader(file)` read the CSV so that each row became a **dictionary**
  like `{'Country Name': 'Argentina', 'Year': '2018', 'Value': '44494502'}`.
  We wrapped it in `list(...)` to get a list of those rows.

### 2. Dig into the nested data

The World Cup dictionary has two keys: `'name'` and `'rounds'`. We saved the
rounds into a variable:

```python
rounds = world_cup_data["rounds"]
```

### 3. Collect every match into one list

Each round has its own list of matches. We wanted **one** flat list of all 64
matches, so we used `.extend()`:

```python
for round_ in rounds:
    matches.extend(round_["matches"])
```

`.append()` would have added each round's whole list as a single item
(a list of lists). `.extend()` adds the items one by one, which is what we want.

### 4. Get the list of teams

Each match lists `team1` and `team2`. Teams play many games, so the same name
appears over and over. A **set** only keeps unique values, so adding every
name to a set gave us exactly 32 teams. We then sorted it into an
alphabetical list.

### 5. Build the starting dictionary

We created one entry per team, with every team starting at zero wins:

```python
combined_data = {team: {"wins": 0} for team in teams}
```

This one-liner is a *dictionary comprehension*: a short way to build a
dictionary with a loop.

### 6. Write a function to find a match winner

```python
def find_winner(match):
    if match["score1"] > match["score2"]:
        return match["team1"]["name"]
    if match["score2"] > match["score1"]:
        return match["team2"]["name"]
    return None  # a tie has no winner
```

### 7. Count the wins

We looped over every match, asked `find_winner` who won, and added 1 to that
team's `wins`. Ties return `None`, so the `if winner:` check skips them.

### 8. Filter the population data

The CSV has almost 13,000 rows covering many years and countries. We only kept
rows where the year is `"2018"` **and** the country is one of our 32 teams.

That only found **27** matches. Five countries were missing. Why?

### 9. Fix mismatched country names (normalization)

The two files spell some countries differently:

| Population file says | World Cup file says |
|----------------------|---------------------|
| Russian Federation | Russia |
| Egypt, Arab Rep. | Egypt |
| Iran, Islamic Rep. | Iran |
| Korea, Rep. | South Korea |
| United Kingdom | England |

The lab gave us a `normalize_location()` function that translates these names.
We ran every row through it before filtering, and saved the fixed name in a
*copy* of the row (so the original data stays untouched). Now all **32** teams
matched.

This kind of cleanup, making the same thing be written the same way
everywhere, is called **normalization**, and it's very common with real data.

### 10. Convert text to numbers

CSV files store everything as text, so populations looked like `'44494502'`
(a string). We converted them with `int(...)` so we can do math on them later.

### 11. Combine everything

Finally, we added each country's population to its entry in `combined_data`:

```python
combined_data[country]["population"] = population
```

Every team now has both `wins` and `population`, and the dictionary is ready
for analysis.

---

## Key Python ideas practiced

- **Data types:** `dict`, `list`, `set`, `str`, `int`, `None`
- **Reading files** with `json` and `csv`
- **Navigating nested data:** `match["team1"]["name"]`
- **Loops and conditions:** `for`, `if`
- **`.append()` vs `.extend()`**
- **Sets** for removing duplicates
- **Dictionary comprehensions**
- **Writing a function** that returns a value
- **Data cleaning:** filtering, normalizing names, converting types
- **Combining data** from two different sources

## Data sources

- World Cup matches: [football.db](https://github.com/openfootball) (public domain)
- Populations: [DataHub.io](https://datahub.io/core/population), originally from the World Bank
