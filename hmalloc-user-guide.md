## Install

You can download HMSDK repository from GitHub. 

```bash
git clone link_to_github
```

- pre-requisit:

  - `cmake` 
  - `libjemalloc-dev `,`libnuma-dev`
  - `g++ `, `curl` for building test
  - `pandoc` for manual (optional)

- Build HMALLOC:

  - HMALLOC consists of user library 1) libhmalloc.so  and tool 2) hmctl. Below commands build both of them.

  ```bash
  cd hmalloc
  mkdir build
  cd build
  cmake ..
  make -j
  ```

## HMALLOC APIs

The hmalloc APIs are heterogeneous memory allocation APIs provided by libhmalloc.so. It provides 9 memory allocation / free APIs. 

`hmmap` / `hmalloc` / `hcalloc` / `hrealloc` / `haligne_alloc` / `hposix_memalign` / `hfree` / `hmalloc_usable_size` 

More information about HMALLOC APIs [here](./doc/hmalloc.md)

## hmctl (heterogeneous memory controller)

The hmctl tool is to control heterogeneous memory allocation policy for HMALLOC APIs provided by libhmalloc.so library.

hmctl controls memory policy with:

​	`-m`, `--membind=node`: allocate memory only from `node` for HMALLOC APIs. This allocates hmalloc area to `node` with `MPOL_BIND` policy.

​	`-p`, `--preferred=node`: Preferably allocate memory on `node` for HMALLOC APIs. This allocates hmalloc area to `node` with `MPOL_PREFERRED` policy.

More information about hmctl [here](./doc/hmctl.md)

#### Example 

Run [example](./test/example.c) with hmctl: 

```bash
cd build
./hmctl -m 0 ./test/example
```