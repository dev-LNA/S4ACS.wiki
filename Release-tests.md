This page presents a list of tests desgined to validate each S4ACS functionality. These tests should be done before a new S4ACS release.

- **When running S4ACS**
   - [ ] The configuration used to initiate S4ACS should be validated.
   - [ ] The external VI should be started.
   - [ ] Three log files should be created: the events log file, errors log file, and keywords log file
   - [ ] The communication with the external applications S4GUI, S4ICS, TCSPD, FOCUSER, and WSTATION should start
   - [ ] The provided image path should be validated
   - [ ] The index of the last acquired image should be determined
   - [ ] The camera should be initialized succesfully

- **When S4ACS is stopped**
   - [ ] The external VIs should be stopped
   - [ ] The camera should be shutted down via the specified security procedure
   - [ ] The log files should be closed


