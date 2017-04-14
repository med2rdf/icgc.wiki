Welcome to the linked-icgc wiki!

Setup RDF Store

    CREATE BIGFILE TABLESPACE rdftbs
    DATAFILE '/u01/app/oracle/oradata/orcl/rdftbs01.dbf' SIZE 5G;

    GRANT INHERIT PRIVILEGES ON USER sys TO mdsys;
    EXECUTE SEM_APIS.CREATE_SEM_NETWORK('rdftbs');

    CREATE USER rdfuser IDENTIFIED BY rdfuser 
    DEFAULT TABLESPACE rdftbs TEMPORARY TABLESPACE temp;

なぜ Summary データではなく、各プロジェクトのデータを使用しているか

 * 未記載
 * 少量のデータでテストするため

