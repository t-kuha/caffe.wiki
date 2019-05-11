- Build command

```shell-session
$ export PATH=<path to zynq-library>/dl-framework/protoc-host:${PATH}
$ CAFFE_LIB_DIR=<path to zynq-library> make -j$(nproc) distribute
```
