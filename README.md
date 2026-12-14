# IMDB review classifier: should I watch it?

A Python script that scrapes a movie's IMDB user reviews and scores their sentiment to suggest whether the movie is worth watching.

## How it works

1. **Ask for a movie**: you type a title, for example `The Tree of Life (2011)`.
2. **Find it**: Selenium drives Chrome to search IMDB and open the movie's user reviews.
3. **Scrape the top 25 reviews** with `requests` and BeautifulSoup.
4. **Score sentiment** with two off-the-shelf classifiers and compare them:
   - [VADER](https://pypi.org/project/vaderSentiment/): rule-based, tuned for social media text.
   - [TextBlob](https://textblob.readthedocs.io/): lexicon-based polarity.
5. **Recommend**: for each classifier, if positive reviews outnumber negative ones, the verdict is watch it.

## Run it

```sh
pip install selenium beautifulsoup4 requests vaderSentiment textblob
python "IMDB Movie Review Classifier using Selenium, BeautifulSoup.py"
```

The script was written in 2021 for the Selenium 3 API with a local [ChromeDriver](https://developer.chrome.com/docs/chromedriver/downloads). Set the ChromeDriver path in the script (around line 19) before running. IMDB's page layout has changed since, so the selectors may need updating.

**Tech:** Python, Selenium, BeautifulSoup, VADER, TextBlob
