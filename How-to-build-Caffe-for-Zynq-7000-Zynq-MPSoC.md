- For Zynq-7000

```shell-session 
$ cp Makefile.zynq.config Makefile.config
$ export PATH=<path to zynq-library>/dl-framework/protoc-host:${PATH}
$ ZYNQ_LIB_DIR=<path to zynq-library> make -j$(nproc) distribute
# Build test if necessary
$ ZYNQ_LIB_DIR=<path to zynq-library> make -j$(nproc) test
```

- For Zynq Ultrascale+

```shell-session
$ cp Makefile.mpsoc.config Makefile.config
$ export PATH=<path to mpsoc-library>/dl-framework/protoc-host:${PATH}
$ MPSOC_LIB_DIR=<path to mpsoc-library> make -j$(nproc) distribute
$ MPSOC_LIB_DIR=<path to mpsoc-library> make -j$(nproc) test
```