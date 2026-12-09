#### 6.2.2.1 Program

In **[1: Program]**, select a welder and open a program such as Common Program or Schedule Program. Available programs and settings depend on the welder and its stored spec file.

<p align="center"><img src="../../../_assets/6_11_eng.png" width="70%" alt="Program selection screen"></p>
<p align="center"><em>Figure 6.11 Program selection</em></p>

To change a setting, select a row with a current value and choose **[Edit value]**. Check the allowed range and unit, enter the new value, and select **[Apply]**. Verify the target and value in the confirmation dialog.

##### Single-schedule program

Some programs, such as Common Program, contain settings that apply across welding schedules. An edit applies to that program on the selected welder.

<p align="center"><img src="../../../_assets/6_13_eng.png" width="70%" alt="Single-schedule program screen"></p>
<p align="center"><em>Figure 6.12 Single-schedule program</em></p>

##### Multi-schedule program

Use a multi-schedule program to view and set welding conditions by schedule. Select **[Inst No.]** to choose a schedule. **[Edit value]** applies only to the selected schedule.

<p align="center"><img src="../../../_assets/6_14_eng.png" width="70%" alt="Multi-schedule program screen"></p>
<p align="center"><em>Figure 6.13 Multi-schedule program</em></p>

##### Batch Data Write

Write a value for **one selected item** to multiple schedules on the target welder. This differs from [Series Copy](../6-2-1-data-management/4-sericopy.md), which copies the selected programs rather than a single item.

1. In a multi-schedule program, select the item row and choose **[Data batch write]**.
2. Enter the value, target welder, first instance, and last instance.
3. Select **[Apply]**, then verify the item, value, target welder, and schedule range in the confirmation dialog.

If an error occurs or the operation is stopped, some schedules may already have changed. Read back the target settings before trying again.

<p align="center"><img src="../../../_assets/6_15_eng.png" width="70%" alt="Batch data write screen"></p>
<p align="center"><em>Figure 6.14 Batch data write</em></p>
