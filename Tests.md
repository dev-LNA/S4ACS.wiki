This page presents some tests of S4ACS


# High cadence image aquisition

This section describes the experiments done to test the performance of the acquisition system during the acquisition of images with high cadence.

An experiment was done to determine the time between the end of a high-rate image series acquisition and the time required for S4ACS to finish saving all the images to disk. To this end, the SPARC4 channel 2 camera was configured with full-frame resolution, no binning, and a readout rate of 30 MHz for different combinations of exposure times and number of frames. For exposure times greater than 40 ms, the frame-transfer option was used. For each combination, the time interval between the end of acquisition and the end of image writing to disk was calculated using the respective timestamps of these processes recorded in the log file. The results are presented in the table below.

| Texp (s) | #frames | Total Exp. Time (s) | Time to save the data  (s) |
|----------|---------|----------|---------|
|    1e-5    |      500     |  5e-3      | 67      |
|     1e-5   |     1000    |  1e-2      |  134      |
|      1e-5  |     1500    |   1.5e-2  | 200     |
|    0.05    |      500      |   25        | 68     |
|    0.05    |     1000     |    50       | 133     |
|    0.05    |     1500     |    75       | 198     |
|    0.1      |      500      |     50      | 55     |
|    0.1      |     1000    |    100      | 101      |
|    0.1      |     1500    |    150      | 153     |
|    0.2      |      500     |     100     | 0.197    |
|    0.2      |     1000    |      200    | 1.36    |
|    0.2      |     1500    |     30       | 2.16    |
|    0.25    |      500     |      125    | 0.160    |
|    0.25    |     1000    |      250    | 0.168    |
|    0.25    |     1500    |     375     | 0.183    |

Based on these data, it can be observed that the time required for S4ACS to save all images to disk was approximately the same for the cases where texp=1e-5 s and 0.05 s. For the experiment with texp=0.2 s, this time reduced to an order of magnitude of a few seconds, while for the case where texp=0.25 s, this value was approximately constant for all values ​​of the number of frames used. This result is related to the use of the camera's frame-transfer mode and indicates that the average time required to write an image is 170 ms, added to some internal application delays.


Next, some experiments were done based on the previously presented results, to test the system performance even further. These experiments were designed to investigate the capability of the system in acquiring series of images that are large enough to allow the observation of a scientific object during a time interval of 30 minutes. The table below shows some experiments performed to meet this demand. Those results were the total exposure time is smaller than 30 minutes presents a configuration for which the quantity of data alocated in the RAM memory for a 30 minutes observation exceeds 90%. For this reason, the length of the series was limited to prevent the system to run out of memory. The columns display an experiment identifier, the exposure time and number of frames used, the total exposure time of the image series, and the time required to save all images. 


| Exp ID | Texp (s) | #frames | Total Exp. Time (s) | Time to save the data  (s) |
|--------------|----------|---------|----------|---------|
|         1          |    0.1      |     6000    |     600      | 626   |
|         2          |    0.1      |     18000  |     1800    | ---     |
|         3          |    0.15    |     9000    |     1350    |  475    |
|         4          |    0.2      |     9000    |     1800    | 8.49  |

For the experiment 1, the total exposure time is comparable to the time needed to save the images in the computer disk. For experiment 2, the amount of data allocated in the RAM memory was larger than 90% and, therefore, the experiment needed to be aborted. Experiment 4 shows that the acquisition of high cadence image series with an exposure time of 0.2 can be done without extrapolating the acquisitionj system limitations.


## Now using AndorSolis

This section described the tests of image acquisition with high cadence using the software provided by the manufacturer of the SPARC4 cameras, named AndorSolis. Our intent with this test is to obtained a comparison of the performance provided by this software and S4ACS. This test was done using the acquisition computer 2 and the channel r of SPARC4. The camera was configured with a full-frame resolution, no bining, EM mode, and a readout rate of 30 MHz. The image acquisition was done using the kinetic mode and frame transfer options, for different number of frames and exposure times. In addition, the time to save the acquired data was calculated based on the "Criated in" and "Last modification" timestamps found in the metadata of the generated FITS files. Table bellow presents the results obtained is this experiment.

| Exp ID | Texp (s) | #frames | Total Exp. Time (s) | Time to save the data  (s) |
|--------------|----------|---------|----------|---------|
|         1          |    0.1      |     6000    |     600     | 244 |
|         3          |    0.15     |     9000    |     1350    | |
|         4          |    0.2      |     9000    |     1800    | |

Some considerations for the presented results are the fact that AndorSolis waits for the acquisition to finish before starting to write the data into the computer disk. However, when writting the images into the disk, the data is split in several FITS files composed of cubes of ~500 images. This characteristic is considered the main reason for the difference of the times between S4ACS and AndorSolis.
