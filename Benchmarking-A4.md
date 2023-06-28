Step 1: Download a representative from [here](https://www.pingcap.com/tidb/).

Step 2: Install the database and configure the columnar store following the [instructions](https://docs.pingcap.com/tidb/v5.0/use-tiflash).

Step 3: Configure the A4.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A4.props
```

Step 4: Data Generation and Loading
```
cd HyBench-2023

sudo -u root mysql -c 'create database hybench_sf1x;'

bash hybench -t sql -c conf/A4.props -f conf/ddl_A4.sql

[optional] bash hybench -t gendata -c conf/A4.props -f conf/stmt_A4.toml

psql -h localhost -U postgres -d hybench_sf1x -f conf/load_data_A4.sql
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A4.props -f conf/create_index_A4.sql
``` 

Step 6: Run the Benchmark 
``` 
bash hybench -t runall -c conf/A4.props -f conf/stmt_A4.toml
``` 