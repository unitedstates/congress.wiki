This project is public code that gathers and produces bulk data about legislation in Congress, from 1973 to the present. Right now, data is collected from [THOMAS.gov](http://thomas.gov), an official source for legislative information, run by the Library of Congress.

## Download in bulk

Current and archival data is available for public download, using Github's file hosting. You can download ZIP files containing a JSON file for every bill in each Congress since 1973.

Data for the current Congress is refreshed nightly. There is no need to download it more frequently than this; the official sources are not updated in real time.

112th Congress - 2011-2012 (Current)
111th Congress - 2009-2010 (Previous)
110th Congress - 2007-2008
109th Congress - 2005-2006

## Fields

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