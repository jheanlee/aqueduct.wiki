## Pre-compiled Binaries
You can directly download the binaries from the [release](https://github.com/jheanlee/Sphere-Linked/releases/latest) page.
Currently, there are binaries for:

| File         | Description                       |
|--------------|-----------------------------------|
| *linux-amd64 | For Linux on x86-64 based systems |
| *mac-apple   | For macOS on Apple sillicon (arm) |

If your platform is not here, or binaries do not run on your machine, you should use other methods.
You can view details about the pre-compiled binaries on the [Pre-Compiled Binaries](https://github.com/jheanlee/Sphere-Linked/wiki/Pre%E2%80%90Compiled-Binaries) page

## Build from Source
### Requirements
To build from source, you will need the following installed:

| Item                                                                          | Description                                |
|-------------------------------------------------------------------------------|--------------------------------------------|
| A C++ compiler (gcc recommended for linux, Apple clang recommended for macOS) | A C++ compiler with at least C++17 support |
| CMake                                                                         | A tool that simplifies the build process   |
| OpenSSL                                                                       | A library for SSL connections and hashing  |
| OpenSSL (dev)                                                                 | Development package for OpenSSL            |
| SQLite3                                                                       | Database                                   |
| SQLite3 (dev)                                                                 | Development package for SQLite3            |
| UUID Lib (dev)                                                                | A library for uuid                         |
| CLI11 (dev)                                                                   | A library for clean argument parsing       |

#### Debian/Ubuntu (apt)
```
sudo apt update && \
sudo apt install -y git gcc g++ cmake openssl libssl-dev sqlite3 libsqlite3-dev uuid-dev libcli11-dev
```

#### Fedora (dnf)
```
sudo dnf install -y git gcc g++ cmake openssl openssl-devel sqlite3 sqlite-devel libuuid-devel cli11-devel
```

For other distros, or if you have issues installing them, please refer to their documentation.

### 1. Clone the source from our repo
```
git clone https://github.com/jheanlee/Sphere-Linked.git
```

### 2. Switch to the directory and create a build directory
```
cd Sphere-Linked && mkdir build
```

### 3. Run CMake
```
cmake . ..
```

Note: If `Could NOT find OpenSSL` error appears, try commenting out (add a `#` at the beginning of the line) `set(OPENSSL_USE_STATIC_LIBS TRUE)` in `CMakeLists.txt`.

### 4. Run make
```
make
```

Now you should see the binaries `sphere-linked-server` and `sphere-linked-client` in the directory.


***

We will continue expand deploy options in the future.