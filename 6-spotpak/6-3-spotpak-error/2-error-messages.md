### 6.3.2 Error Messages and Troubleshooting

These are examples of messages shown during SPOTPAK operations. They are distinct from the welder codes shown in **[Error History]**. Message wording may vary by software version.

| Category | Example message or symptom | What to check or do |
| --- | --- | --- |
| Spec file | The spec file contains an error, or class or error information was not saved correctly. | Verify the welder number. Fetch its spec file again from **[Data Management → Spec file fetch]**. |
| Input value | The value is outside the allowed range. | Check the displayed range, unit, decimal precision, and schedule number. |
| Copy destination | The source and destination welder numbers are the same. | Select different numbers for a live welder-to-welder copy. To restore a backup to the same number, select **[To use the stored data]**. |
| Copy compatibility | Welder versions do not match. | Check the source and destination welder versions, the saved data, and the destination spec file. Do not use an incompatible file. |
| Backup data | The welder data file cannot be read, or a backup value is outside the allowed range. | Check that the backup for the specified welder exists and is compatible with the destination. Do not restore a damaged file or one that failed validation. |
| Save | The spec file or welder data could not be saved. | Check available storage and file status on the **main controller**. |
| Controller connection | Data transfer between the main controller and TP failed. | Check the connection between the main controller and TP. |
| Welder communication | The welder is not connected or did not respond to a read. | Check welder power, the DeviceNet connection, and node status. An online welder may still fail to respond to an individual read. |
| Timeout | The request timed out. | Check the operation status and the connections between the controller, TP, and welder. Do not repeat the same write until you know its outcome. |
| Copy failure | The copy did not complete. | Check the reported cause. If writing had already started, some values may have changed. Read back the destination values before retrying. |

If the problem recurs, record the **operation, welder number, time, message, and any displayed code** and report them to support.
