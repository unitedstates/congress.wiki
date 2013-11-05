## Scraping votes

    ./run votes [--force [--fast] ]

The script will cache all downloaded pages, and it will not re-fetch them from the network unless a `--force` flag is passed. The `--fast` flag will have the scraper download only votes taken in the last three days, which is the time during which most vote changes and corrections are posted.

You can supply a few kinds of flags, such as limit and congress as above. Votes are grouped by the Senate and House into two sessions per Congress, which (in modern times) roughly follow the calendar years. Senate votes are numbered uniquely by session. House vote numbering continues consecutively throughout the Congress. To get votes from 2012, run:

    ./run votes --congress=112 --session=2012

To get only a specific vote, pass in the ID for the vote. For the Senate vote 50 in the 2nd session of the 112th Congress:

    ./run votes --vote_id=s50-112.2012

