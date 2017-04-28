# Features
- Download a PDF report of meal tallies in specified date range (almost solves [#3](https://github.com/codeforsanjose/SJPL-MealTally/issues/3))
- Loads libraries dynamically from mongodb collection `libraries` [#4](https://github.com/codeforsanjose/SJPL-MealTally/issues/4)
- Quick and dirty updates to web design via Ionic 3 [#6](https://github.com/codeforsanjose/SJPL-MealTally/issues/6)
- Screenshots viewable in [this Google Drive folder](https://drive.google.com/drive/u/0/folders/0Bz6NDNcMZEg6cUUyZ2twS3ZVQ2c)
- To view a prototype deployed on heroku, see codeforsanjose's slack channel `#treemap`.

# API Endpoints

| Endpoint | Method | Description |
|-|-|-|
| /api/libraries | GET | Retrieve all library documents |
| /api/meals/:start/:end | GET | Retrieve a report of all meal tally entries in date range [start, end] (e.g. `/api/meals/2017-04-23/2017-04-29`). See report schema for more info. |
| /api/meals | POST | Create a new meal tally entry |
| /api/log | POST | Create a new log entry (i.e. food, refrigerator, etc.) |

# MongoDB Collections
- **libraries**: collection of Library documents
- **meals**: collection of Meal documents
- **logs**: collection of Log documents

# MongoDB Document Schema
- **Library**:
  - *_id* - unique document id; created automatically by mongodb
  - *name* - string of library's name
  - *address* - string of library's address
  - *city* - string of library's city
  - *state* - string of library's state
  - *zip_code* - string of library's zip code
  - *phone_number* - string of library's landline telephone
  - *longitude* - string of library's longitude coordinate
  - *latitude* - string of library's latitude coordinate
- **Meal**:
  - *_id* - unique document id; created automatically by mongodb
  - *date* - string of submission time in ISO-8601 format
  - *library_id* - string of Library document id from where a meal tally was submitted
  - *mealType* - string of meal type (e.g. Breakfast, Lunch)
  - *numReceivedMeals* - number of meals received from vendor
  - *numLeftoverMeals* - number of leftover meals used
  - *numStaffMeals* - number of meals served to staff
  - *numChildrenMeals* - number of meals served to children
  - *numAdultMeals* - number of meals served to adults
  - *numVolunteerMeals* - number of meals served to volunteers
  - *numWastedMeals* - number of non-reimbursable meals (i.e. damaged, spoiled, spilled, misplaced, etc.)
  - *signature* - string of user's signature
- **Log**:
  - *_id* - unique document id; created automatically by mongodb
  - *date* - string of submission time in ISO-8601 format
  - *library_id* - string of Library document id from where a log was submitted
  - *logType* - string of log type (e.g. Food, Refrigerator)
  - *description* - string that describes log
  - *temperature* - number of temperature in units Fahrenheit
  - *comment* - string of comment with details about log

# Report schema

NOTE: Reports are not in the database yet, but this schema has that potential to be stored in say a `reports` collection once we pin down SJPL's requirements for the PDF layout.

- **Report**:
  - *_id* - unique document id; created automatically by mongodb
  - *totalReceived* - number of total meals received by vendor
  - *totalLeftover* - number of total leftover meals used
  - *totalStaff* - number of total meals served to staff
  - *totalChildren* - number of total meals served to children
  - *totalAdult* - number of total meals served to adults
  - *totalVolunteer* - number of total meals served to volunteers
  - *totalWasted* - number of total meals wasted
