# 4.10 Spot system variables


Some setting values and welding status information can be accessed using spot system variables. These variables provide clearance values for each condition, moving and fixed tip wear amounts and total wear amounts for each gun, and completed weld counts. As shown in the illustration below, you can read the values or change them using assignment statements in the command window. However, the total wear amount is read-only.

<p align="center">
 <img src="../_assets/image_93_eng.PNG" width="70%"></img>
 <em><p align="center">Figure 4.23 Spot tip-consumption system variable usage</p></em>
</p>

</br>


|category	|system variable	|content|
|:--:	|:--:	|:--:|
|welding condition|`_spot_cnd[#].fixed_tip_clearance`|Fixed tip clearance value for condition number (#)|
|welding condition|`_spot_cnd[#].moving_tip_clearance`|Moving tip clearance value for condition number (#)|
|welding gun|`_spot_gun[#].fixed_tip_consump`|Fixed tip wear amount for gun number (#)|
|welding gun|`_spot_gun[#].moving_tip_consump`|Moving tip wear amount for gun number (#)|
|welding gun|`_spot_gun[#].total_tip_consump`|Total tip wear amount for gun number (#) (read-only)|
|welding gun|`_spot_gun[#].weld_count`|Number of completed welds for gun number (#) (read/write)<br>(Supported from V70.04-03)|


### Compatibility with previous names

The previous names `_spotcnd` and `_spotgun` can still be used as aliases for `_spot_cnd` and `_spot_gun`, respectively. Both names access the same data, so variable names in existing programs do not need to be changed.

```python
     var clearance=_spot_cnd[1].fixed_tip_clearance
     var wear=_spot_gun[1].fixed_tip_consump
     var count=_spot_gun[1].weld_count
     _spot_gun[1].weld_count=0
```

<br>

{% hint style="warning" %}
- The cunsumption-related variables can apply only to servo and equalizerless guns. 
- In the case of the equalizerless gun, the total consumption amount equals the fixed electrode consumption amount.  
- Any manually set wear amount values will be overwritten by the measured values after a gun search is performed.  
{% endhint %}
