**Android App**
* Date created: yyyyMMdd_HHmmss_SSS.
* Session record folder name: SESSION_yyyyMMdd_HHmmss_SSS. For example, SESSION_20180727_104935_586.
* A session folder contains all recorded EEG, orientation and environment data files. In addition, there is a manifest file containing all recorded files' names. The naming convention of individual files goes as follows:
  * EEG data file: EXPLORE_DAT_yyyyMMdd_HHmmss_SSS.mat.
  * Orientation data file: EXPLORE_ORN_yyyyMMdd_HHmmss_SSS.mat.
  * Environment data file: EXPLORE_ENV_yyyyMMdd_HHmmss_SSS.mat.
* All recorded EEG, orientation and environment data files are aimed to be in .mat format. 

<br>

**Explore Device**
* File assigned number with 3 digits: “###”, min value: 0, max value: 511.
* File assigned number indicates the order in which the files were created. The bigger the number, the newest is the file. It is important to note that the assigned number will start again at min value after it reaches the max value.
* Session record file name: DATA###.BIN. For example, DATA011.BIN.
* All recorded EEG, orientation, environment and timestamp data for a session are saved in the same binary file continuously as described above.

<br>

**NOTE**
> * Explore must allocate enough memory for 8 hours
> recording for a new session. Starting with the old file, explore will delete old session files
> till it gets enough free memory for the next session. So, please save your files first.
> * At the end of a session, user should actively close a recording session
> in order to truncate the session file to its really
> record size. Otherwise it will keep going for its 8 hours recording size in memory.
> This not only causes the risk of losing old files but also its own deletion during the next session if there is not enough
> memory space.