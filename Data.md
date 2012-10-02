

## Download in bulk

tbw

## Fields

Every bill has a JSON file, data.json, with fields related to a bill's name, ID, status, sponsorship, amendments, and history.

These examples use data excerpts for H.R. 3590 from the 111th Congress - the Patient Protection and Affordable Care Act, also known as Obamacare.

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