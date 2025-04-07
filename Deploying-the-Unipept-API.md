> [!IMPORTANT]  
> The API requires some files and a running database to function. Instructions on how to construct these files, and how to start the database can found in the [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array) section of the [unipept-index](https://github.com/unipept/unipept-index) repository. Make sure to follow all the listed steps before proceeding. The API will not be able to start when there are files missing.

**Export the current database version**
```sh
export uniprot_version="2025-01"
```

# Compiling the Unipept API executable

**Clone the [unipept-api](https://github.com/unipept/unipept-api) repository**
```sh
cd ~
git clone https://github.com/unipept/unipept-api.git
```

**Enter the repository and build the project**
```sh
cd unipept-api
cargo build --release
```

# Creating the proteins database
Most information required by the Unipept API is loaded in-memory.
Protein-related information (such as protein's name, database type, etc), however, is too large to fit entirely in-memory.
That's why this is stored in a separate MariaDB-database that's queried by the Unipept API executable.

**Clone the unipept-database repository**
```sh
cd ~
git clone https://github.com/unipept/unipept-database.git
```

> [!WARNING]
> Executing this command will delete any active Unipept database that is still present.
> Proceed only if you are sure you want to update / recreate the protein database.

**Create the Unipept database**
```sh
mariadb -uroot -punipept < unipept-database/schemas_suffix_array/structure_no_index.sql
```

**Fill the database**
```sh
lz4cat "/mnt/data/uniprot-${uniprot_version}/tables/uniprot_entries.tsv.lz4" | mariadb  --local-infile=1 -uroot -punipept unipept -e "LOAD DATA LOCAL INFILE '/dev/stdin' INTO TABLE uniprot_entries;SHOW WARNINGS" 2>&1
```

**Build the indexes for the database**
```sh
mariadb -uroot -punipept unipept < unipept-database/schemas_suffix_array/structure_index_only.sql
```

# Deploying the Unipept API

**Resuming the suffix array screen session**
> [!NOTE]  
> It is possible that the server has no `suffix-array` screen running yet. In that case you can execute the following command to start a new session.
> ```sh
> screen -S suffix-array
> ````

```sh
screen -r suffix-array
```

**Start the API service (from the root of the unipept-api repository)**
```sh
sudo ./target/release/unipept-api -i "/mnt/data/uniprot-${uniprot_version}/suffix-array" -d "mysql://root:unipept@127.0.0.1:3306/unipept -p 80
```

where:
- `-i`: index location = directory holding all index files
- `-d`: database address = address of the MySQL-database
- `-p`: port = port to serve the API on (**default**: 4000 for development, 80 for public)