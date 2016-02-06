Welcome to the nba_analytics wiki!

This is the old / initial ReadMe file description:

"""
This repository contain the python code necessary for scraping NBA data (recap, box score,
play-by-play, and shot locations) from ESPN.  Current code requires a MongoDB install for 
dumping scrapes.  

No real "analytics" at this point.  Still in the works.  Just scraping at this point.

No play-by-play parsing functionality as of now (in progress).  Play by play data left
"unstructured" (i.e. the play statements are raw text, and not mapped onto a set of
players and actions), but I'm hoping to change this at some point.

Just as a note:  other than the shot data, nothing really "eye-opening" / amazing will
come from analyzing this data.  The play by play data recorded is known to be highly
"sparse" (e.g. no information about passing, player locations, etc., etc.), and box score
data is notoriously lacking in data for predictive / expalaniative (is that a word?) purposes.

This project is more meant as a fun way to get soem experience scraping and organizing web
data and developing an analytics pipeline.
"""

The new description is a bit more interesting.  Due to data now posted on the http://stats.nba.com/ page, player and ball position data can now be processed and analyzed.  The current state of affairs focuses on three main purposes:

1. Scrape the data from the NBA page
2. Preprocess and clean the data (specifically the Play-by-play and Moments / Movements data)
3. Merge the PBP and Moments data with the purpose of aligning player and ball positions with game plays
4. Extract the ball transition network from each game (see http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0047445)

