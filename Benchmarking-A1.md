Step 1: Install a representative from [here](hhttps://www.oracle.com/database/technologies/oracle21c-linux-downloads.html) or [here](https://docs.oracle.com/en/database/oracle/oracle-database/21/deeck/index.html).

Step 2: Configure the columnar store following the [instructions](https://docs.oracle.com/en/database/oracle/oracle-database/21/inmem/enabling-the-im-column-store.html).

Step 3: Configure the A1.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A1.props
```

Step 4: Data Generation and Loading
```
cd HyBench-2023

sqlplus /nolog

connect / as sysdba

create pluggable database hybench_sf1x admin user USERNAME identified by USERNAME  ROLES = (dba);

alter pluggable database hybench_sf1x open;

bash hybench -t sql -c conf/A1.props -f conf/ddl_A1.sql

[optional] bash hybench -t gendata -c conf/A1.props -f conf/stmt_A1.toml

bash A1_loader

bash hybench -t sql -c conf/A1.props -f conf/A1_IMCS.sql
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A1.props -f conf/create_index_A1.sql
``` 

Step 6: Run the Benchmark 
``` 
bash hybench -t runall -c conf/A1.props -f conf/stmt_A1.toml
``` 