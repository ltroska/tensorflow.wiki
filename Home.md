## Compiling on Rostam
1) Set the bazel working directory (bazel does not support NFS)
```
export TEST_TMPDIR=/your/directory/here
```

2) Load the bazel module
```
module load bazel/0.4.5
```
3) If not using the system g++, edit the file <tensorflow_dir>/third_party/gpus/crosstool/CROSSTOOL.tpl and add the following around line 59 in the toolchain section, below host_name_system: "local"
```
 linker_flag: "-lstdc++"
 linker_flag: "-L<path_to_gcc_lib>"
 linker_flag: "-Wl,-rpath,<path_to_gcc_lib>"
 linker_flag: "-lm"
```

4) Configure tensorflow
5) Build
