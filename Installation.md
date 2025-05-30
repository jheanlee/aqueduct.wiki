Documentation version: `0.2.0`

## Precompiled Binaries

Download precompiled binaries from the [release page](https://github.com/jheanlee/Aqueduct/releases/latest)

Currently, there are binaries for the following platforms: 

| Suffix      | Target                            |
|-------------|-----------------------------------|
| linux-amd64 | For Linux on x86-64 based systems |
| linux-arm64 | For Linux on arm based systems    |
| mac-arm64   | For macOS on Apple silicon        |

If your platform is not here, or binaries do not run on your machine, you should use other methods.
You can view details about the pre-compiled binaries on the [Pre-Compiled Binaries](https://github.com/jheanlee/Aqueduct/wiki/Pre%E2%80%90Compiled-Binaries) page

## Build from Source
### Requirements
To build from source, you will need the following installed:

| Item                                                                          | Description                                |
|-------------------------------------------------------------------------------|--------------------------------------------|
| A C++ compiler (gcc recommended for linux, Apple clang recommended for macOS) | C++ compiler with at least C++17 support |
| CMake                                                                         | A tool that simplifies the build process   |
| OpenSSL                                                                       | A library for SSL connections and hashing  |
| OpenSSL (dev)                                                                 | Development package for OpenSSL            |
| SQLite3                                                                       | Database                                   |
| SQLite3 (dev)                                                                 | Development package for SQLite3            |
| UUID Lib (dev)                                                                | A library for uuid                         |
| CLI11 (dev)                                                                   | A library for clean argument parsing       |
| nlohmann_json (dev)                                                           | A library for json                         |
| Rust & Cargo                                                                  | Rust & package manager                     |
| Node.js & nvm                                                                 | Node.js & package manager                  |

##### Debian/Ubuntu (apt)
```
sudo apt update && \
sudo apt install -y git gcc g++ cmake openssl libssl-dev sqlite3 libsqlite3-dev uuid-dev libcli11-dev nlohmann-json3-dev && \
curl https://sh.rustup.rs -sSf | sh
```

##### Fedora (dnf)
```
sudo dnf install -y git gcc g++ cmake openssl openssl-devel perl sqlite3 sqlite-devel libuuid-devel cli11-devel json-devel && \
curl https://sh.rustup.rs -sSf | sh
```

For other distros, or if you have issues installing them, please refer to their documentation.

#### Node.js
Install Node.js and nvm with the script on [their website](https://nodejs.org/en/download)

**\*\*Restart your shell if you have just installed cargo and nvm\*\***

### 1. Clone the source from our repo
```
git clone https://github.com/jheanlee/Aqueduct.git
```

### 2. Switch to the directory and create a build directory
```
cd Aqueduct && mkdir build && cd build
```

### 3. Run CMake
```
cmake ..
```

Note: If `Could NOT find OpenSSL` error appears, try commenting out (add a `#` at the beginning of the line) `set(OPENSSL_USE_STATIC_LIBS TRUE)` in `CMakeLists.txt`.

### 4. Run make
```
make
```

Now you should see the directories `aqueduct-server` and `aqueduct-client` in the build directory.


***

We will continue to expand deploy options in the future.