### During App Development

***

- DOC (P. Stireman) are pointing their data upload-to-sftp process at their dev database, which includes x and y coordinates and confidence scores.

- Data will not change so it does not need to be pulled from sftp often (at all?)

- Map application development should hit their dev data

### For App Production

***
- The production database schema is still in flux, and will be different than their dev data

- The data-to-sftp process will run daily and forklift will need to pick up the daily changes

- All database records are submitted from their database to sftp on each data transfer