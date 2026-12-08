#### 6.2.1.2 Data Backup


<br>

<p align=center>
<img src="../../../_assets/6_6_eng.png" width="70%"></img>
<em><p align="center">Figure 6.6 Data Backup</p></em>
</p>

<br>


Data Backup saves the welder's settings to the ${cont_model} controller. Enter the welder number, select **[OK] within the page**, and confirm the operation. The TP's bottom **[OK]** closes the page when idle; it does not start a backup.

The backup file is updated only after all reads succeed. A failed or stopped backup leaves the previous file intact. The duration depends on the amount of data and communication conditions.

The backed-up data can be effectively used in the following cases:

- ① When you want to store a backup of the welder's configuration values

- ② When you want to modify the data of another welder connected to the ${cont_model} controller

- ③ When you want to apply batch updates to welders connected to another ${cont_model} controller