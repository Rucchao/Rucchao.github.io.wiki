Step 1: Download a representative from [here](https://www.pingcap.com/tidb/).

Step 2: Install the database and configure the columnar store following the [instructions](https://docs.pingcap.com/tidb/v5.0/use-tiflash).

Step 3: Configure the A2.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A2.props
```

Step 4: Data Generation and Loading
```
cd HyBench-2023

mysql -u [username] -p -e "create database hybench_sf1x";

bash hybench -t sql -c conf/A2.props -f conf/ddl_A2.sql

bash hybench -t gendata -c conf/A2.props -f conf/stmt_A2.toml [notes: optional if the data has been generated] 

vim conf/load_data_A2.sql [notes: configure the data path] 

bash hybench -t sql -c conf/A2.props -f conf/load_data_A2.sql
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A2.props -f conf/create_index_A2.sql
``` 

Step 6: Run the Benchmark 
``` 
bash hybench -t runall -c conf/A2.props -f conf/stmt_A2.toml
``` 