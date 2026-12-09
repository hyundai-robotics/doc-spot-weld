### 6.1.1 Advantages and Features

#### Advantages

- Operate the robot and welder and manage welder settings from the TP.
- Use DeviceNet for communication and wiring between the robot controller and the welder.
- Back up and restore welder settings and review error history for maintenance.

#### Features

- Connect up to four supported weld timers. When replacing a timer with another model, check compatibility, communication settings, and the corresponding spec file.
- View and edit the settings available on the welder, including Common Program, Schedule Program, and Stepper Program.
- View monitor data, the latest welding results, and the history of configured welder error inputs.

Table 6.1 File types (`#` represents the welder number)

| File type | File name | Description |
| --- | --- | --- |
| Welder spec file | `ROBOT.NS#` | Stores the welder's setting and monitoring fields, valid ranges, and error descriptions. |
| Welder data backup | `ROBOT.ND#` | Stores program settings read from the welder. |
