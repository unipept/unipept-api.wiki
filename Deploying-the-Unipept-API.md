> [!IMPORTANT]  
> The API requires some files and a running database to function. Instructions on how to construct these files, and how to start the database can found in the [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array) section of the [unipept-index](https://github.com/unipept/unipept-index) repository. Make sure to follow all the listed steps before proceeding. The API will not be able to start when there are files missing.

**Install Rust and Cargo**
Follow the instructions [here](https://doc.rust-lang.org/cargo/getting-started/installation.html) to install Rust and Cargo.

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
That's why this is stored in a separate OpenSearch database that's queried by the Unipept API executable.

Follow these guides ([\[1\]](https://github.com/unipept/unipept-database/wiki/Setup-and-configure-OpenSearch) and [\[2\]](https://github.com/unipept/unipept-database/wiki/Build-and-import-proteins-into-OpenSearch)) on the wiki of the `unipept-database` repository for more information on how to set up the proteins database.
Make sure that all of these proteins are imported into a running OpenSearch instance, that's accessible for the Unipept API (we use the default port 9200 in the next parts of this guide).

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

**Create a directory to keep track of the API logs**
```sh
mkdir -p /var/log/unipept-api
```

**Start the API service (from the root of the unipept-api repository)**
```sh
sudo ./target/release/unipept-api -i "/mnt/data/uniprot-${uniprot_version}/suffix-array" -d "localhost:9200" -p 80 >> /var/log/unipept-api/api.log 2>> /var/log/unipept-api/api_error.log
```

where:
- `-i`: index location = directory holding all index files
- `-d`: database address = address of the running OpenSearch instance (using the default port 9200 here).
- `-p`: port = port to serve the API on (**default**: 4000 for development, 80 for public)