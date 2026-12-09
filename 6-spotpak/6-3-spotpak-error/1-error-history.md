### 6.3.1 Error Detection and History

#### Configure error signal addresses

1. Open **Welder Interface (SPOTPAK) → 3: Error History**.
2. Select **F1 [Error signal]** at the bottom of the TP screen.
3. Enter the FB block and bit for each welder's error input and select **[Apply]**. For example, `6.1` means `FB6.1`. Check the controller's FB allocation and the welder's signal settings for the actual address. Leave the address blank for any welder you do not want to monitor.
4. Check the applied address and `ON`/`OFF` state at the top of the history screen. If the state is `Pending` or `Unknown`, check the FB allocation, DeviceNet node status, and welder settings. If only some addresses were applied, check the entries that show errors.

<p align="center"><img src="../../_assets/6_spotpak_fault_settings_eng.png" width="70%" alt="Error signal address settings"></p>

#### Review error history

- SPOTPAK records an error when a monitored input changes from `OFF` to `ON`. An input already `ON` when monitoring starts is not recorded as a new error. Short or closely spaced signals can be missed.
- The latest 30 entries appear newest first and show the **time, welder number, code, and message**. Timestamps use the **main controller's local time**.
- Error descriptions come from the stored spec file. If the code cannot be read, the Code column shows `—` and the Message column shows why.
- SPOTPAK issues the N166 notice after saving the entry. The history entry can still be saved even if the notice does not appear. This notice does not replace the existing error-stop function.

<p align="center"><img src="../../_assets/6_spotpak_fault_history_eng.png" width="70%" alt="Welder error history screen"></p>
