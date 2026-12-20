# WebScrapping

## TL;DR
A BeautifulSoup script that scrapes Empire's "100 best movies" list (through the Wayback Machine) and saves it in order, from 1 to 100, to a text file.

## What
`main.py` downloads an archived copy (2020-05-18) of Empire Online's best-movies feature, extracts the 100 titles and writes them to `movie_lis.txt`. The page lists the films from 100 down to 1, so the script reverses the order.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise web scraping with BeautifulSoup and writing results to a file.

## How

### Data
- Source: `https://web.archive.org/web/20200518073855/https://www.empireonline.com/movies/features/best-movies-2/`
- Output: `movie_lis.txt`, one title per line.

### Approach
1. Fetch the page with `requests`.
2. Parse it with BeautifulSoup and collect the text of every `h3.title`.
3. Reverse the list and write it to `movie_lis.txt` as UTF-8.

### Tech stack
Python 3.11 (from the PyCharm project config), requests, BeautifulSoup4.

## Results
The committed `movie_lis.txt` has 100 entries, from `1) The Godfather` to `100) Stand By Me`.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install requests beautifulsoup4
python main.py   # overwrites movie_lis.txt
```

## Links
- Repo: https://github.com/AchintyaShah25/WebScrapping
- Source page (archived): https://web.archive.org/web/20200518073855/https://www.empireonline.com/movies/features/best-movies-2/
