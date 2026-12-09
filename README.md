# pg_onnx

[![ONNX Runtime](https://img.shields.io/github/v/release/microsoft/onnxruntime?filter=v1.32.0&label=ONNX%20Runtime)](https://github.com/microsoft/onnxruntime)
[![License](https://img.shields.io/github/license/kibae/pg_onnx)](https://github.com/kibae/pg_onnx/blob/main/LICENSE)

----

- [ONNX: Open Neural Network Exchange](https://onnx.ai/)
- **ONNX Runtime integrated with PostgreSQL. Perform ML inference with data in your database.**
- PostgreSQL creates a process every new client connects. If every process ran ONNX inference, the system and GPU would
  run out of memory. pg_onnx runs **[onnxruntime-server](https://github.com/kibae/onnxruntime-server)** as a background
  worker and creates and recycles one onnx runtime session per ONNX file.

```mermaid
graph LR
    subgraph P[PostgreSQL]
        direction LR
        PM((postmaster))
        PS1[postgres]
        PS2[postgres]
        PS3[postgres]
        TABLE[(onnx model data)]
        subgraph ONNX[pg_onnx Background Worker]
            direction TB
            OS[onnxruntime-server]
            ONNX1([onnxruntime\nsession:\nmodel1])
            ONNX2([onnxruntime\nsession:\nmodel2])
            OS -. " create/execute session " .-o ONNX1 & ONNX2
        end
        PM -. " fork " .-o PS1 & PS2 & PS3
        PM -. " dynamic background worker " .-o ONNX
        PS3 <-- " import model " --> TABLE
        PS1 & PS2 & PS3 <-- " ONNX operation " --> ONNX
    end
    C[Client trying to use pg_onnx] ==> PS3
```

----

<!-- TOC -->

- [Supported Platforms and PostgreSQL Versions](#supported-platforms-and-postgresql-versions)
- [Build pg_onnx](#build-pg_onnx)
    - [Requirements](#requirements)
    - [Install ONNX Runtime](#install-onnx-runtime)
    - [Install dependencies](#install-dependencies)
    - [Compile and Install](#compile-and-install)
- [Functions](#functions)
    - [ONNX Model Functions](https://github.com/kibae/pg_onnx/wiki/Functions#onnx-model-functions)
        - [pg_onnx_import_model(TEXT, TEXT, BYTEA, JSONB, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_import_modeltext-text-bytea-jsonb-text)
        - [pg_onnx_drop_model(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_drop_modeltext-text)
        - [pg_onnx_list_model()](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_list_model)
        - [pg_onnx_inspect_model_bin(BYTEA, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_inspect_model_bin-bytea-jsonb)
    - [ONNX Session Functions](https://github.com/kibae/pg_onnx/wiki/Functions#onnx-session-functions)
        - [pg_onnx_create_session(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_create_sessiontext-text)
        - [pg_onnx_describe_session(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_describe_sessiontext-text)
        - [pg_onnx_execute_session(TEXT, TEXT, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_execute_sessiontext-text-jsonb)
        - [pg_onnx_destroy_session(TEXT, TEXT, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_destroy_sessiontext-text-jsonb)
        - [pg_onnx_list_session()](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_list_session)
- [How to use](#how-to-use)
    - [Install extension](#install-extension)
    - [Simple Usage](#simple-usage)
    - [Using inference results with triggers](#using-inference-results-with-triggers)

----

# Supported Platforms and PostgreSQL Versions

| Platform      | Ubuntu                                                                                                                                                        | MacOS                                                                                                                                                       |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PostgreSQL 13 | ![Ubuntu PG13](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql13.json) | Not tested (Homebrew no longer provides PG13)                                                                                                               |
| PostgreSQL 14 | ![Ubuntu PG14](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql14.json) | Not tested (Homebrew no longer provides PG14)                                                                                                               |
| PostgreSQL 15 | ![Ubuntu PG15](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql15.json) | ![MacOS PG15](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-macos-pgsql15.json) |
| PostgreSQL 16 | ![Ubuntu PG16](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql16.json) | ![MacOS PG16](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-macos-pgsql16.json) |
| PostgreSQL 17 | ![Ubuntu PG17](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql17.json) | ![MacOS PG17](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-macos-pgsql17.json) |
| PostgreSQL 18 | ![Ubuntu PG18](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql18.json) | ![MacOS PG18](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-macos-pgsql18.json) |
| PostgreSQL 19 | ![Ubuntu PG19](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-ubuntu-pgsql19.json) | ![MacOS PG19](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/kibae/a6e5351fdbced3d780f4f153e99de723/raw/pg_onnx-macos-pgsql19.json) |

- macOS builds install PostgreSQL from [Homebrew](https://formulae.brew.sh/), which no longer provides the
  PostgreSQL 13 and 14 formulae (`postgresql@13` disabled on 2026-03-01, `postgresql@14` disabled on 2026-11-30), so
  those versions are not tested on macOS. Both have also reached upstream end-of-life (PG13 on 2025-11-13, PG14 on
  2026-11-12) according to the [PostgreSQL versioning policy](https://www.postgresql.org/support/versioning/).
- Ubuntu builds install PostgreSQL from the [PGDG apt repository](https://apt.postgresql.org/), which still provides
  13 through 19.

----

# Build pg_onnx

## Requirements

- [PostgreSQL](https://www.postgresql.org/) >= 13
- [ONNX Runtime](https://onnxruntime.ai/)
- [Boost](https://www.boost.org/)
- [CMake](https://cmake.org/)
- CUDA(*optional, for Nvidia GPU support*)

----

## Install ONNX Runtime

#### Linux

- Use `download-onnxruntime-linux.sh` script
    - This script downloads the latest version of the binary and install to `/usr/local/onnxruntime`.
    - Also, add `/usr/local/onnxruntime/lib` to `/etc/ld.so.conf.d/onnxruntime.conf` and run `ldconfig`.
- Or manually download binary from [ONNX Runtime Releases](https://github.com/microsoft/onnxruntime/releases).

#### Mac OS

```shell
brew install onnxruntime
```

----

## Install dependencies

#### Ubuntu/Debian

```shell
sudo apt install cmake libboost-all-dev libpq-dev postgresql-server-dev-all
```

##### (optional) CUDA support (CUDA 12.x/13.x, cuDNN 9.x)

- Follow the instructions below to install the CUDA Toolkit and cuDNN.
    - [CUDA Toolkit Installation Guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
    - [CUDA Download for Ubuntu](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_network)

```shell
# CUDA 12
sudo apt install cuda-toolkit-12 libcudnn9-dev-cuda-12
# CUDA 13
sudo apt install cuda-toolkit-13 libcudnn9-dev-cuda-13
```

#### Mac OS

```shell
brew install cmake boost postgresql@19
export PATH="$(brew --prefix postgresql@19)/bin:$PATH"
```

----

## Compile and Install

#### Git clone

- Clone the repository with submodules.
    - [ONNX Runtime Server](https://github.com/kibae/onnxruntime-server) is included as a submodule.
    - If you already cloned the repository, run `git submodule update --init --recursive` to update submodules.

```shell
git clone --recursive https://github.com/kibae/pg_onnx.git
```

```shell
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build --target pg_onnx --parallel
sudo cmake --install build/pg_onnx
```

----

# Functions

- Provides several functions for importing ONNX file and executing and managing it.
- [ONNX Model Functions](https://github.com/kibae/pg_onnx/wiki/Functions#onnx-model-functions)
    - [pg_onnx_import_model(TEXT, TEXT, BYTEA, JSONB, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_import_modeltext-text-bytea-jsonb-text)
    - [pg_onnx_drop_model(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_drop_modeltext-text)
    - [pg_onnx_list_model()](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_list_model)
    - [pg_onnx_inspect_model_bin(BYTEA, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_inspect_model_bin-bytea-jsonb)
- [ONNX Session Functions](https://github.com/kibae/pg_onnx/wiki/Functions#onnx-session-functions)
    - [pg_onnx_create_session(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_create_sessiontext-text)
    - [pg_onnx_describe_session(TEXT, TEXT)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_describe_sessiontext-text)
    - [pg_onnx_execute_session(TEXT, TEXT, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_execute_sessiontext-text-jsonb)
    - [pg_onnx_destroy_session(TEXT, TEXT, JSONB)](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_destroy_sessiontext-text-jsonb)
    - [pg_onnx_list_session()](https://github.com/kibae/pg_onnx/wiki/Functions#pg_onnx_list_session)

----

# How to use

## Install extension

```sql
CREATE
EXTENSION IF NOT EXISTS pg_onnx;
```

## Simple Usage

- Import an ONNX file and get the inference results.

```sql
SELECT pg_onnx_import_model(
               'sample_model', --------------- model name
               'v20230101', ------------------ model version 
               PG_READ_BINARY_FILE('/your_model_path/model.onnx')::bytea, -- model binary data
               '{"cuda": true}'::jsonb, ------ options
               'sample model' ---------------- description
       );

SELECT pg_onnx_execute_session(
               'sample_model', -- model name
               'v20230101', ----- model version
               '{
                 "x": [[1], [2], [3]],
                 "y": [[3], [4], [5]],
                 "z": [[5], [6], [7]]
               }' --------------- inputs
       );
```

- Depending on the type and shape of the inputs and outputs of the ML model, you can see different results. Below is an
  example of the result.

```
                            pg_onnx_execute                             
--------------------------------------------------------------------------------
 {"output": [[0.7488641738891602], [0.8607008457183838], [0.9725375175476074]]}
```

## Using inference results with triggers

- When data is added, use the BEFORE INSERT trigger to update some columns with ML inference results.
- *Depending on your ML model, this can have a significant performance impact, so be careful when using it.*
- [Example](https://github.com/kibae/pg_onnx/blob/main/pg_onnx/expected/05-trigger.out)

```sql
-- Create a test table
CREATE TABLE trigger_test
(
    id         SERIAL PRIMARY KEY,
    value1     INT,
    value2     INT,
    value3     INT,
    prediction FLOAT
);

-- Create a trigger function
CREATE
OR REPLACE FUNCTION trigger_test_insert()
    RETURNS TRIGGER AS
$$
DECLARE
result jsonb;
BEGIN
    result
:= pg_onnx_execute_session(
            'sample_model', 'v20230101',
            JSONB_BUILD_OBJECT(
                    'x', ARRAY [[NEW.value1]],
                    'y', ARRAY [[NEW.value2]],
                    'z', ARRAY [[NEW.value3]]));

    -- output shape: float[-1,1]
    -- eg: {"output": [[0.6492120623588562]]}
    NEW.prediction
:= result -> 'output' -> 0 -> 0;
RETURN NEW;
END;
$$
LANGUAGE plpgsql;

-- Create a trigger
CREATE TRIGGER trigger_test_insert
    BEFORE INSERT
    ON trigger_test
    FOR EACH ROW
    EXECUTE PROCEDURE trigger_test_insert();
```

## ORT Extensions Support (onnxruntime-extensions)

If your model relies on custom ops provided by onnxruntime-extensions, load the extension libraries by passing the
`extensions` array in the options when importing the model. Libraries are registered in array order.

```sql
SELECT pg_onnx_import_model(
               'e5-tok',
               'v1',
               PG_READ_BINARY_FILE('/PATH/tokenizer.onnx')::bytea,
               '{"extensions": ["libortextensions.so"]}'::jsonb,
               'e5 tokenizer'
       );
```

The legacy single-path form `'{"ortextensions_path": "libortextensions.so"}'::jsonb` is still accepted and is normalized
into the `extensions` array on input and on echo. See [docs/functions.md → Model Options](docs/functions.md#model-options)
for the full set of supported keys (`cuda`, `extensions`, `session_options`).

## Contributors

<a href="https://github.com/kibae/pg_onnx/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=kibae/pg_onnx" />
</a>
