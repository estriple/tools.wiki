# Oracle11g manage

### 문자셋 확인 및 변경


    select * from nls_database_parameters where parameter = 'NLS_CHARACTERSET';

    update props$ set value$='AL32UTF8' where name='NLS_CHARACTERSET'; 
    update props$ set value$='AL32UTF8' where name='NLS_NCHAR_CHARACTERSET';
    commit;
    shutdown immediate;
    startup;


### DB 이관시 import 순서

    [링크](http://www.ideasound.co.kr/index.php/sql-developer-database-copy/)
    [링크](https://offbyone.tistory.com/162)
    [링크 : 테이블 생성시 옵션](https://yangyag.tistory.com/151)