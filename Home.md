<br/>
This project is public code that gathers and produces bulk data about legislation in Congress, from 1973 to the present. Right now, data is collected from [THOMAS.gov](http://thomas.gov), an official source for legislative information, run by the Library of Congress.

## Download in bulk

Current and archival data is available for public download, using Github's file hosting. You can download ZIP files containing a JSON file for every bill in each Congress since 1973.

Data for the current Congress is refreshed nightly. There is no need to download it more frequently than this; the official sources are not updated in real time.

112th Congress - 2011-2012 (Current)
111th Congress - 2009-2010 (Previous)
110th Congress - 2007-2008
109th Congress - 2005-2006

## Documentation

Every bill has a JSON file, data.json, with fields related to a bill's ID, status, names, sponsorship, amendments, and history.

These examples use data excerpts from [H.R. 3590](http://www.govtrack.us/congress/bills/111/hr3590) from the 111th Congress - the Patient Protection and Affordable Care Act, also known as Obamacare.

### Basic information

    {
      "bill_id": "hr3590-111", 
      "bill_type": "hr", 
      "number": "3590", 
      "congress": "111", 
      "introduced_at": "2009-09-17"
    }

Bill IDs are of the form [bill_type][number]-[congress]. Bills are renumbered at the beginning of each elected Congress. A "Congress" is a two year period in which there are no nationwide elections to elect new members. The 111th Congress was from January 2009 to December 2010. In modern times, sessions of Congress begin in January and end in December, but this hasn't always been the case, and doesn't need to be.

Bill types can be: **hr**, **hres**, **hjres**, **hconres**, **s**, **sres**, **sjres**, **sconres**.

All introduction dates are dates, not specific times.

### Titles

    {
      "official_title": "An act entitled The Patient Protection and Affordable Care Act.", 
      "popular_title": "Health care reform bill", 
      "short_title": "Patient Protection and Affordable Care Act", 
      "titles": [
        {
          "as": null, 
          "title": "Health care reform bill", 
          "type": "popular"
        }, 
        {
          "as": "enacted", 
          "title": "Patient Protection and Affordable Care Act", 
          "type": "short"
        }, 
        {
          "as": "amended by senate", 
          "title": "An act entitled The Patient Protection and Affordable Care Act.", 
          "type": "official"
        }
      ]
    }

Bills can have official titles (almost always), "short" titles (sometimes), and "popular" titles (rare). They can have many of these titles, given at various stages of a bill's life. The current official, short, and popular titles are kept in top-level official_title, short_title, and popular_title fields.

Popular titles are assigned by the Library of Congress, and can be added at any time.

### Summary and keywords

    {
      "subjects": [
        "Abortion", 
        "Administrative law and regulatory procedures", 
        "Adoption and foster care"
      ], 

      "summary": "Patient Protection and Affordable Care Act - Title I: Quality, Affordable Health Care for All Americans..."
    }

The Library of Congress assigns official summaries to some bills, and official keywords to most bills. These values are written by a human in the Library of Congress, and are not usually present when information on the bill is first published. They can be added at any time.

### Bill history

    {
      "history": {
        "house_passage_result": "pass", 
        "house_passage_result_at": "2010-03-21T22:48:00-05:00", 
        "senate_passage_result": "pass", 
        "senate_passage_result_at": "2009-12-24", 
        "vetoed": false,
        "awaiting_signature": false, 
        "enacted": true, 
        "enacted_at": "2010-03-23"
      }
    }

The ``history`` section contains a number of useful flags and timestamps for documenting the life cycle of a bill. Timestamps can be either dates or times - as of now, the House provides time information and the Senate does not.

Not appearing above: **house_override_result**, **house_override_result_at**, **senate_override_result**, **senate_override_result_at** document results and times for attempts to override a veto. **vetoed_at** and **awaiting_signature_since** provide timestamps if their corresponding flag fields are set to ``true``.