# 6.3 Abnormalities and Errors

### Configure the error signal address

1. Open **Welder Interface (SPOTPAK) → 3: Error History**.
2. Select **F1 [Error signal]** at the bottom of the TP screen.
3. Enter the FB block and bit for each welder's error input and select **[Apply]**. For example, `6.1` means `FB6.1`. Check the actual FB allocation and signal configuration for your equipment. Leave a welder's address blank if you do not want to monitor it.
4. Check the address and its `ON`/`OFF` state at the top of the history screen. If it is pending or unavailable, check the FB allocation, DeviceNet node status, and welder settings. If only some addresses were applied, correct the rows with errors.

<p align="center"><img src="../../_assets/6_spotpak_fault_settings_eng.png" width="70%" alt="Error signal address settings"></p>

### Check error history

- The system records an error when the monitored input changes from `OFF` to `ON`. An input that is already `ON` when monitoring starts is not recorded as a new error. Brief signals or repeated transitions may be missed.
- The latest 30 entries show the **time, welder number, code, and message**, newest first. The timestamp uses the **main controller's local time**.
- The error description comes from the stored specification. If the code is unavailable, the Code column shows `—` and the message explains why. The N166 welder error notice is issued after saving the history; it does not replace the existing error-stop function.

<p align="center"><img src="../../_assets/6_spotpak_fault_history_eng.png" width="70%" alt="Welder error history screen"></p>

### Messages and corrective actions

- A welder can be online while an individual read receives no response. If it repeats, record the operation, welder number, and error code for troubleshooting.

<br>

  - Code: There is an error in the characteristic data file.
  - Description: A problem has occurred with the stored characteristic data file.
Please update the characteristic data through Data Management  --> Import Characteristic Data.


<br>
 
   - Code: The value exceeds the allowable range. [Range]
   - Description: The entered value is outside the permitted range.
Please re-enter a value within the valid range.

<br>

   - Code: The source welder number and the destination welder number are the same.
   - Description: This applies to a live welder-to-welder copy. To restore a backup to the same welder number, select **[To use the stored data]**.

<br>

   - Code: Class information was not saved correctly.
   - Description: A problem has occurred with the class-related information in the characteristic data.
Please update the characteristic data through Data Management  --> Import Characteristic Data.

<br>

   - Code: Error information was not saved correctly.
   - Description: A problem has occurred in the welder-error-related information within the characteristic data.
Please update the characteristic data through Data Management  --> Import Characteristic Data.

<br>

 - Code: Data transmission between the main board and the T/P has failed.
 - Description: This error appears when a communication fault occurs while writing or retrieving welder data.
Please check the connection status between the controller and the T/P.

<br>

  -  Code: The welder is not connected.
  -  Description: The welder with the specified number is not properly connected via DeviceNet.
Please check the connection status.

<br>

  -  Code: Copy operation failed.
  -  Description: Data copying between welders was not completed successfully.
Please verify the welder's network and communication status, then try again.

<br>

 - Code: There is an error in the welder data file.
 - Description: A problem occurred while loading the welder data file.
Please check whether the file exists and verify the integrity of the data.

<br>

  - Code: Characteristic data was not saved correctly.
  - Description: An error occurred while saving the characteristic data file.
Please check that sufficient storage space is available on the controller, then try again.
<br>

  - Code: Failed to save data.
  - Description: An error occurred during the data saving process.
Please ensure that there is enough storage space on the controller and try again.

<br>

   - Code: Welder versions do not match.
   - Description: The versions of the welders involved in the data copy operation do not match, so the copy cannot be performed.
Please check whether the file version or the welder version has been changed.

<br>

   - Code: Timeout occurred.
   - Description: This occurs when communication between the main board and the T/P is unstable, or when the controller's processing time is excessively long.
Please try again.
<br>

   - Code: Data contains errors.
   - Description: Some values in the backed-up data file fall outside the valid range.
