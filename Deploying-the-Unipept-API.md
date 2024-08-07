> [!IMPORTANT]  
> The API requires some files and a running database to function. Instructions on how to construct these files, and how to start the database can found in the [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array) section of the [unipept-index](https://github.com/unipept/unipept-index) repository. Make sure to follow all the listed steps before proceeding. The API will not be able to start when there are files missing.

# Building the Unipept API

**Clone the [unipept-api](https://github.com/unipept/unipept-api) repository**
```sh
git clone https://github.com/unipept/unipept-api
```

**Switch to the *rust-implementation* branch**
```sh
git switch rust-implementation
```

**Enter the repository and build the project**
```sh
cd unipept-api
cargo build --release
```

# Deploying the Unipept API

**Resuming the suffix array screen session**
> [!WARNING]  
> It is possible that the server has no `suffix-array` screen running yet. In that case you can execute the following command to start a new session.
> ```sh
> screen -S suffix-array
> ````

```sh
screen -r suffix-array
```

**Start the API service (from the root of the unipept-api repository)**
```sh
sudo ./target/release/unipept-api -i <index_location> -d <database-address> -p <port>
```
where:
- index_location: The location of all index files (**default**: `/mnt/data/uniprot-{version}/suffix-array`)
- database_address: Address of the database (**default**: `mysql://{user}:{password}@127.0.0.1:3306/unipept`)
- port: port to serve (**default**: 4000 for development, 80 for public)