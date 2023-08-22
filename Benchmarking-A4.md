Step 1: Install the database from [here](https://developers.sap.com/group.hxe-install-binary.html) or [here](https://developers.sap.com/tutorials/hxe-ua-install-using-docker.html).

Step 2: Configure the A4.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A4.props
```

Step 3: Data Generation and Loading
```
cd HyBench-2023

hdbsql -i 90 -d SYSTEMDB -u SYSTEM -p HXEHana1

CREATE SCHEMA hybench1x_column;

SET SCHEMA hybench1x_column;

bash hybench -t sql -c conf/A4.props -f conf/ddl_A4.sql

[optional] bash hybench -t gendata -c conf/A4.props -f conf/stmt_A4.toml

bash hybench -t sql -c conf/A4.props -f conf/load_data_A4.sql
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A4.props -f conf/create_index_A4.sql
``` 

Step 6: Run the Benchmark 
``` 
bash hybench -t runall -c conf/A4.props -f conf/stmt_A4.toml
``` 