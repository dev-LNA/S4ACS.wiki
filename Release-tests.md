This page presents a list of tests desgined to validate each S4ACS functionality. These tests should be done before a new S4ACS release.

# When running S4ACS
- [ ] The configuration used to initiate S4ACS should be validated.
- [ ] The external VI should be started.
- [ ] Three log files should be created: the events log file, errors log file, and keywords log file
- [ ] The communication with the external applications S4GUI, S4ICS, TCSPD, FOCUSER, and WSTATION should start
- [ ] The provided image path should be validated
- [ ] The index of the last acquired image should be determined
- [ ] The camera should be initialized succesfully

# During the S4ACS execution

## General functionalities
- [ ] S4ACS should publish a status message every 1000 ms when in the idle state, and every 200 ms for any other case.
- [ ] A message should be logged in the events log file everytime S4ACS restablish/loose communication with an external application. In addition, the status of this communication should also be written in the published S4ACS status message.
- [ ] When running, S4ACS should log several messages as a function of the log level STATUS, DEBBUG, INFO, WARNING, ERROR, and CRITICAL.
- [ ] S4ACS should create three new log files every day at 12h UTC.


## Treat command VI
- [ ] A `SET` command should be accepted only when S4ACS is in the IDLE state. Otherwise, a warning should be logged.
- [ ] A `STOP_APP` command should be accepted only when S4ACS is in the IDLE state. Otherwise, a warning should be logged. When receiveing a `STOP_APP` command, S4ACS should stop execution.
- [ ] A `WRITE_SETUP` command should be accepted only when S4ACS is in the IDLE state. Otherwise, a warning should be logged.
- [ ] A `WAIT_EXPOSE_COMMAND` command should be accepted only when S4ACS is in the IDLE state. Otherwise, a warning should be logged.
- [ ] An `EXPOSE` command should be accepted only if there is no error in the provided operation mode or if S4ACS is in the `STOP_ACQUISITION`, `WAIT_EXPOSE_COMMAND` states. Otherwise, a warning should be logged.
- [ ] In receiving an `EXPOSE` command, S4ACS should validate the current condition of the retarder waveplate, in case of polarimetric acquisitions. 
- [ ] A `STOP_ACQUISITION` command should be accepted only before the end of an image series. Otherwise, a warning should be logged.
- [ ] A `PAUSE_ACQUISITION` command should be accepted only before the end of an image series. Otherwise, a warning should be logged.
- [ ] A `RESUME_ACQUISITION` command should be accepted only if the current acquisition is paused. Otherwise, a warning should be logged.
- [ ] An `ABORT_ACQUISITION` command should be accepted only during an exposition or before the end of an image series. For this last case, the `ABORT_ACQUISITION` command is interpreted as a `STOP_ACQUISITION` command. In case no condition is met, a warning should be logged.

## Run VI
- [ ] When receiving a request for a new operation mode, the provided parameters should be validated as a function of the allowed intervals and predefined values, when applicable. Moreover, there are some parameters that present an interdependence, which are sutther and sub-image parameters. Every paramters should be tested for valid and invalid values. In case of invalid values, a warning should be logged in the events log file.
- [ ] The camera operation mode should be set only if no error is detected in the operation mode
- [ ] The image readout time should be validated as a function of the operation mode
- [ ] When verifying the waveplate condition, S4ACS should log a warning if, after 1.5 s of the exposure request, the waveplate stills not ready.
- [ ] S4ACS should freeze the information to be written in the image header right before the start of the exposure
- [ ] If the exposure effect time was smaller than `0.95 x texp`, a warning message should be logged and an error flag should be written in the image header.
- [ ] When receiving an abort acquisition request, the current acquisition should be aborted and S4ACS should be set to the IDLE state.
- [ ] If S4ACS is run in the video mode, no image should be created after an exposure.
- [ ] A message should be logged after then end of an image series acquisition and the end of written the images to disk.
- [ ] If the acquisition is paused, S4ACS should wait for the resume command request.
- [ ] If the acquisition is stopped, S4ACS should finish the acquisition of the current sequence/cycle and change to the IDLE state.
- [ ] When receiveing a request for configuring one fo the acquisition parameters, the provided value should be validated as a function of the allowed interval or predefined values, when applicable. Besides, an error should be logged in the case of any inconsistency. 
- [ ] The request for configuring a new acquisition parameter should be accepted only if the provided value is valid.
- [ ] The number of sequences and waveplate positions should be validated as a function of the provided `WAVEPLATE_POS` parameter.

# When S4ACS is stopped
- [ ] The external VIs should be stopped
- [ ] The camera should be shutted down via the specified security procedure
- [ ] The log files should be closed


