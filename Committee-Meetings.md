The committee_meetings scraper pulls upcoming House and Senate committee meetings from http://docs.house.gov/Committee and http://www.senate.gov/general/committee_schedules/hearings.xml, respectively. To run the scraper:

    ./run committee_meetings --force --debug

This outputs two JSON files:

    data/committee_meetings_house.json
    data/committee_meetings_senate.json.

Each meeting is assigned a GUID. If you re-run the scraper (without deleting the output JSON files), the GUIDs will be preserved from run to run so that you can tell when meetings are added or revised. For Senate committee meetings, we preserve the GUID by a heuristic. The House provides stable IDs.

The House-side scraper is very slow. Each meeting is requested from a separate file whose response time seems to be pretty slow.