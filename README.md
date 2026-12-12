# Music Library System

A Python `Song` class that stores each song's name, artist and genre,
and keeps totals across all songs.

## Features

- Counts the total number of songs
- Lists unique artists and genres
- Counts songs per genre and per artist

## Setup

```bash
pipenv install
pipenv shell
```

## Usage

Run `python` from inside the `lib` folder:

```python
from song import Song

Song("99 Problems", "Jay Z", "Rap")
print(Song.count)        # 1
print(Song.genre_count)  # {'Rap': 1}
```

## Tests

```bash
pytest
```

![Passing tests](screenshot.png)