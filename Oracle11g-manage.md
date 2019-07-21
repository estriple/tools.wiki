# Oracle11g manage

### 문자셋 확인 및 변경


    select * from nls_database_parameters where parameter = 'NLS_CHARACTERSET';

    update props$ set value$='AL32UTF8' where name='NLS_CHARACTERSET'; 
    update props$ set value$='AL32UTF8' where name='NLS_NCHAR_CHARACTERSET';
    commit;
    shutdown immediate;
    startup;