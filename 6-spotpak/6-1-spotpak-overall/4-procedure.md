### 6.1.4 Operating Procedure

With an official controller release that includes SPOTPAK, no separate installation is required. Set up the welder interface as follows:

1. Configure **DeviceNet communication** between the robot controller and the welder. See the [Industrial Communication Manual](https://hrbook-hrc.web.app/#/view/doc-industrial-communication/en-${cont_model}/README?cont_model=${cont_model}) for details.
2. In the controller's Spot Welding settings, configure the **welder interface** for the gun.
3. Open **System → Application Parameters → Spot Welding → Welder Interface (SPOTPAK)**. In [Spec File Fetch](../6-2-spotpak-functions/6-2-1-data-management/1-specfile.md), check the welder's connection status and fetch its spec file.
4. Use [Program](../6-2-spotpak-functions/6-2-2-data-setting-monitoring/1-program.md) to view or change welding settings. Stop robot and welding operations before changing settings.
5. If needed, configure signals in the controller's **Welder signal I/O** menu and create the PLC and robot (JOB) programs according to the weld timer specifications.

To use welder error history, configure each welder's error input as described in [Error Detection and History](../6-3-spotpak-error/1-error-history.md).
