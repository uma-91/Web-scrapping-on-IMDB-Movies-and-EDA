# IMDb Movies Data Scraping

## Overview

This project demonstrates how to scrape movie data from IMDb using Python. The project includes scripts to collect information such as movie titles, release years, ratings, genres, director names, and more. The scraped data can be used for data analysis, visualization, or as a dataset for machine learning projects.

## Features

- Scrapes IMDb movie details (title, year, rating, genre, director, etc.)
- Supports scraping multiple pages or specific movie lists (e.g., Top 250)
- Saves data to CSV or JSON format
- Handles basic request throttling and error handling

## Requirements

- Python 3.x
- Libraries:
  - `requests`
  - `beautifulsoup4`
  - `pandas` (optional, for data manipulation)
  - `lxml` (optional, for faster parsing)

Install dependencies using:
```sh
pip install requests beautifulsoup4 pandas lxml
```

## How to Use

1. **Clone this repository:**
   ```sh
   git clone https://github.com/uma-91/Web-scrapping-on-IMDB-Movies-and-EDA.git
   cd imdb-movies-scraper
   ```

2. **Configure the script:**
   - Open `imdb_webscraper.py`.
   - Set the target IMDb URL or adjust parameters as needed (e.g., for Top 250 movies).

3. **Run the scraper:**
   ```sh
   python imdb_webscraper.py
   ```
   - The output file (e.g., `imdb_movies.csv`) will be generated in the project folder.

## Example Output

| Title                 | Year | Rating | Genre         | Director        |
|-----------------------|------|--------|---------------|-----------------|
| The Shawshank Redemption | 1994 | 9.3    | Drama         | Frank Darabont  |
| The Godfather         | 1972 | 9.2    | Crime, Drama  | Francis Ford Coppola |

## Notes

- IMDb's terms of service restrict automated data extraction. Use responsibly and for educational purposes only.
- For larger datasets, consider using the [IMDb official datasets](https://www.imdb.com/interfaces/).
- If you encounter captchas or blocks, reduce request frequency or use proxies.

## License

This project is open-source and available under the MIT License. See [LICENSE](LICENSE) for details.

---

**Disclaimer:** This project is for educational and research purposes only. The author is not affiliated with IMDb.
