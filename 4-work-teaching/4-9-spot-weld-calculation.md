# 4.9 Calculation of spots in spot welding

`_spot_gun[gun number].weld_count` is a system variable for reading or setting the number of completed welds for the gun. <br>
It can be used to compare the completed weld count in a work section with the expected count. <br>
Supported from V70.04-03.

### Syntax

```python
     var count=_spot_gun[1].weld_count
     _spot_gun[1].weld_count=0
```

Gun numbers start from 1.

### Notes

- The counter increments by 1 when welding is determined to be complete for the gun. When multiple guns are used, each gun's completed weld count increments separately.
- Tip dressing and servo gun automatic setting operations are not counted as welds.
- The counters for all guns are automatically reset to 0 at the start of a cycle.
- The counters are saved and restored as part of the spot welding power-failure backup data in `spot_weld_bkup.json`.

### Sample

In the following example, the expected number of welds in a completed work section is 34. Execute the comparison after the last weld has finished and before the next cycle starts or the counter is reset.

```python
     if (_spot_gun[1].weld_count != 34)
         var backup_result=auto_backup()
         if (backup_result != 0)
             print "Automatic backup request failed: ",backup_result
         endif
     endif
```

`auto_backup()` returns the result of the request without waiting for the backup to finish. A return value of 0 means that the request was accepted, not that the backup has finished. For details, refer to [auto_backup in the HRScript Manual](https://hrbook-hrc.web.app/#/view/doc-hrscript/en/10-etc/2-func/7-auto_backup?cont_model=${cont_model}).
