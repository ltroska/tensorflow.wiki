1) Load the bazel module
```
module load bazel/0.4.5
```
2) Set the bazel working directory (bazel does not support NFS)
```
export TEST_TMPDIR=/your/directory/here
```
3) Potentially adapt third_party/hpx/hpx_configure.bzl to always configure repository
4) Configure tensorflow, but **do not build**!

5) If not using the system g++, edit the protobuf.bzl file in $TEST_TMPDIR/<SOME_HASH_HERE>/external/protobuf/protobuf.bzl, find the ctx.action and add env=ctx.configuration.default_shell_env at the end ([see here](https://gist.github.com/taylorpaul/3e4e405ffad1be8355bf742fa24b41f0)), i.e.:

```
  if args:
    ctx.action(
        inputs=inputs,
        outputs=ctx.outputs.outs,
        arguments=args + import_flags + [s.path for s in srcs],
        executable=ctx.executable.protoc,
        mnemonic="ProtoCompile",
        env=ctx.configuration.default_shell_env,
    )
```

6) Build, e.g.
```
bazel build -c opt --copt=-mavx --copt=-mavx2 --copt=-mfma --copt=-mfpmath=both --copt=-msse4.2 --config=hpx //tensorflow/tools/pip_package:build_pip_package
```
7) Build python wheel, e.g.
```
bazel-bin/tensorflow/tools/pip_package/build_pip_package <output_path_for_wheel>
```
8) Install wheel
```
pip install --user <path_to_wheel>
```