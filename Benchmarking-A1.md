Step 1: Download a representative from [here](https://www.pingcap.com/tidb/).

Step 2: Install the database and configure the columnar store following the [instructions](https://docs.pingcap.com/tidb/v5.0/use-tiflash).

Step 3: Configure the A1.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A1.props
```

Step 4: Data Generation and Loading
```
cd HyBench-2023

sudo -u root mysql -c 'create database hybench_sf1x;'

bash hybench -t sql -c conf/A1.props -f conf/ddl_A1.sql

[optional] bash hybench -t gendata -c conf/A1.props -f conf/stmt_A1.toml

psql -h localhost -U postgres -d hybench_sf1x -f conf/load_data_A1.sql
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A1.props -f conf/create_index_A1.sql
``` 

Step 6: Run the Benchmark 
``` 
bash hybench -t runall -c conf/A1.props -f conf/stmt_A1.toml
``` 