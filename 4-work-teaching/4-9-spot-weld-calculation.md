# 4.9 스폿용접 타점 계산

`_spot_gun[건번호].weld_count`는 해당 건의 용접 완료 타점 수를 읽거나 설정하는 시스템 변수입니다.<br> 
작업 구간의 용접 완료 타점 수를 예정된 타점 수와 비교하여 사용할 수 있습니다.<br>
(V70.04-03 이상 지원)

### 문법

```python
     var count=_spot_gun[1].weld_count
     _spot_gun[1].weld_count=0
```

건번호는 1부터 시작합니다. 

### 참고사항

- 해당 건의 용접 완료가 판정되면 카운터가 1 증가합니다. 여러 건으로 용접하면 각 건의 완료 타점 수가 각각 증가합니다.
- 팁드레싱과 서보건 자동 설정 동작은 용접 타점으로 계산하지 않습니다.
- 사이클 시작 시 모든 건의 카운터가 자동으로 0으로 초기화됩니다.
- 카운터는 스폿 정전 백업 데이터인 `spot_weld_bkup.json`에 포함되어 저장·복원됩니다.

### 사용 예

아래 예는 이미 용접을 완료한 작업 구간의 예정 타점 수가 34개인 경우입니다. 마지막 용접 완료 후, 다음 사이클 시작이나 카운터 초기화 전에 비교문을 실행하십시오.

```python
     if (_spot_gun[1].weld_count != 34)
         var backup_result=auto_backup()
         if (backup_result != 0)
             print "자동 백업 요청 실패: ",backup_result
         endif
     endif
```

`auto_backup()`은 백업 완료를 기다리지 않고 요청 결과를 반환합니다. 반환값 0은 백업 완료가 아니라 요청 접수를 의미합니다. 자세한 내용은 [HRScript 설명서의 auto_backup 함수](https://hrbook-hrc.web.app/#/view/doc-hrscript/ko/10-etc/2-func/7-auto_backup?cont_model=${cont_model})를 참조하십시오.


