# 4.10 스폿 시스템 변수

일부 설정값과 용접 상태는 스폿 시스템 변수를 이용하여 접근할 수 있습니다. 스폿 시스템 변수는 조건별 클리어런스 값, 건별 이동전극·고정전극의 마모량과 전체 마모량, 용접 완료 타점 수를 제공합니다. 아래 그림과 같이, 명령어 창에서 변수의 값을 읽거나 대입문으로 변경할 수 있습니다. 단, 전체 마모량은 읽기 전용입니다.

<p align="center">
 <img src="../_assets/image_93.png" width="70%"></img>
 <em><p align="center">그림 4.23 스폿 마모량 시스템 변수 사용예</p></em>
</p>

<br>

|분류|시스템 변수|내용|
|:--:|:--:|:--:|
|용접조건|`_spot_cnd[#].fixed_tip_clearance`|조건번호(#)의 고정전극 클리어런스 값|
|용접조건|`_spot_cnd[#].moving_tip_clearance`|조건번호(#)의 이동전극 클리어런스 값|
|용접건|`_spot_gun[#].fixed_tip_consump`|건번호(#)의 고정전극 마모량|
|용접건|`_spot_gun[#].moving_tip_consump`|건번호(#)의 이동전극 마모량|
|용접건|`_spot_gun[#].total_tip_consump`|건번호(#)의 전체 마모량(읽기 전용)|
|용접건|`_spot_gun[#].weld_count`|건번호(#)의 용접 완료 타점 수(읽기·쓰기)<br>(V70.04-03 이상에서 지원)|


### 기존 명칭과의 호환성

기존 `_spotcnd`와 `_spotgun`은 각각 `_spot_cnd`와 `_spot_gun`의 호환 명칭으로 계속 사용할 수 있습니다. 신·구 명칭은 같은 데이터에 접근하므로 기존 프로그램의 변수명을 반드시 변경할 필요는 없습니다. 

```python
     var clearance=_spot_cnd[1].fixed_tip_clearance
     var wear=_spot_gun[1].fixed_tip_consump
     var count=_spot_gun[1].weld_count
     _spot_gun[1].weld_count=0
```

<br>

{% hint style="warning" %}
- 마모량 관련 시스템 변수는 서보건 및 Eqless 건에만 적용이 가능합니다.
- 임의 설정한 마모량 값은 건서치 이후 측정된 값으로 변경됩니다.
{% endhint %}
