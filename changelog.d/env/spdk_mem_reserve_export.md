Exported `spdk_mem_reserve()` from the shared `libspdk_env_dpdk` library. It was
declared in `spdk/env.h` but missing from the library's symbol map, so only static
builds could link it.
