Step 1: Download a representative from [here](https://cloud.google.com/alloydb/docs/omni/install).

Step 2: Install the database and configure the columnar store following the [instructions](https://cloud.google.com/alloydb/docs/columnar-engine/about).

Step 3: Configure the A3.props in the conf folder.

```
vim https://github.com/Rucchao/HyBench-2023/blob/master/conf/A3.props
```

Step 4: Data Generation and Loading
```
cd HyBench-2023

psql -h localhost -U postgres -c 'create database hybench_sf1x;'

bash hybench -t sql -c conf/A3.props -f conf/ddl_A3.sql

[optional] bash hybench -t gendata -c conf/A3.props -f conf/stmt_A3.toml

psql -h localhost -U postgres -d hybench_sf1x -f conf/load_data_A3.sql

bash conf/A3_IMCS [secondary_ip]
```

Step 5: Index Building 
```
bash hybench -t sql -c conf/A3.props -f conf/create_index_A3.sql
``` 
Step 6: Run the Benchmark
```
bash hybench -t runall -c conf/A3.props -f conf/stmt_A3.toml
```