### 6.2.1.1 Importing Characteristic Data



<br>

<p align=center>
<img src="../../../_assets/6_5_eng.png" width="70%"></img>
<em><p align="center">Figure 6.5 Characteristic Data Import Screen</p></em>
</p>

<br>

Use **1: Spec file fetch** to import the welder's characteristic data. It defines program and monitoring fields, valid ranges, and welder error descriptions.

<br>

The functions of each part of the screen shown in Figure 6.5 are as follows:
- ① Welder Status: Red indicates online; gray indicates offline. The last known indication may remain visible if the status cannot be refreshed. An online welder may still fail to respond to an individual read.

- ② Welder selection: Select the number of the welder from which the characteristic data will be downloaded.

- ③ Characteristic Data: Shows the file already stored on the controller, not the result of a new download.
- ④ **[Download]**: Opens a confirmation for the selected welder. The file is updated only after the data has been read and validated. A failed or stopped download leaves the previous file intact.

When the specification offers Korean and English item names, the selected language is used when fetching the file. To store item names in the other language, change the display language and fetch the file again.
