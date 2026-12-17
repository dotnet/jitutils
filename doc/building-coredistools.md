# Building coredistools

## Building on Windows with Visual Studio 2022

1. Checkout the jitutils repository:
```
git clone https://github.com/dotnet/jitutils.git
cd jitutils
```

2. Checkout the [dotnet/llvm-project](https://github.com/dotnet/llvm-project) repository into a subdirectory named src/llvm-project,
at the commit pinned by `LLVMSourceCommit` in [coredistools-variables.yml](../eng/pipelines/coredistools-variables.yml):
```
git init src\llvm-project
cd src\llvm-project
git fetch --depth 1 https://github.com/dotnet/llvm-project.git 5220a78ab120398609b5849beb16658514f827c2
git checkout --detach FETCH_HEAD
cd ..\..
```

3. Build `llvm-tblgen.exe`:
```
build-tblgen.cmd
```

This builds llvm-tblgen.exe and puts it in the `bin` subdirectory.

4. Add the `bin` subdirectory to the `PATH`:
```
set "PATH=%cd%\bin;%PATH%"
```

This puts the just built lldb-tblgen.exe on the `PATH`.

5. Build `coredistools.dll` for a combination of target OS and architecture.
Build Windows x64, Windows x86, and Windows ARM64 binaries:
```
build-coredistools.cmd win-x64
build-coredistools.cmd win-x86
build-coredistools.cmd win-arm64
```

The file will be copied to subdirectory `artifacts` after the command finishes. E.g., for win-x64:
```
dir /A:-D /B /S artifacts\win-x64
F:\echesako\git\jitutils\artifacts\win-x64\bin\coredistools.dll
F:\echesako\git\jitutils\artifacts\win-x64\lib\coredistools.lib
```

### Building Debug binaries

The `build-coredistools.cmd` script is set up to build a Release build. To create a Debug build with a PDB file
for debugging, change the `--config Release` line to `--config Debug`.

## Building on Linux / Mac

1. Checkout the jitutils repository:
```
git clone https://github.com/dotnet/jitutils.git
cd jitutils
```

2. Checkout the [dotnet/llvm-project](https://github.com/dotnet/llvm-project) repository at the commit pinned by
`LLVMSourceCommit` in [coredistools-variables.yml](../eng/pipelines/coredistools-variables.yml):
```
git init src/llvm-project
git -C src/llvm-project fetch --depth 1 https://github.com/dotnet/llvm-project.git 5220a78ab120398609b5849beb16658514f827c2
git -C src/llvm-project checkout --detach FETCH_HEAD
```

3. Start the Docker container in which the build will be run:
```
docker run -it --rm --entrypoint /bin/bash -v ~/git/jitutils:/opt/code -w /opt/code mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net10.0-cross-amd64
```

4. Install necessary dependencies (in Docker):
You need to install the `ncurses-compat` package because the Azure Linux container we use doesn't have libtinfo.so.5, which the built
llvm-tblgen needs to be able to run. (Note that we build in the Azure Linux container, but we also run some built binaries, namely llvm-tblgen,
as part of the build process.)
```
sudo tdnf install -y ncurses-compat
```

5. Build `llvm-tblgen` (in Docker):
```
./build-tblgen.sh linux-x64 /crossrootfs/x64
```

This builds llvm-tblgen and puts it in the `bin` subdirectory.

6. Add `llvm-tblgen` to the PATH (in Docker):
```
export PATH=$(pwd)/bin:$PATH
```

7. Build `libcoredistools.so` for Linux x64 (in Docker):
```
./build-coredistools.sh linux-x64 /crossrootfs/x64
```

The file will be copied to subdirectory `artifacts` after the command finishes:
```
find ./artifacts -name libcoredistools.so
./artifacts/linux-x64/bin/libcoredistools.so
./artifacts/linux-x64/lib/libcoredistools.so
```

8. Build `libcoredistools.so` for Linux arm64 under Docker:
```
docker run -it --rm --entrypoint /bin/bash -v ~/git/jitutils:/opt/code -w /opt/code mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net10.0-cross-arm64
sudo tdnf install -y ncurses-compat
export PATH=$(pwd)/bin:$PATH
./build-coredistools.sh linux-arm64 /crossrootfs/arm64
```

9. Build `libcoredistools.so` for Linux arm under Docker:
```
docker run -it --rm --entrypoint /bin/bash -v ~/git/jitutils:/opt/code -w /opt/code mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net10.0-cross-arm
sudo tdnf install -y ncurses-compat
export PATH=$(pwd)/bin:$PATH
./build-coredistools.sh linux-arm /crossrootfs/arm
```

10. Build `libcoredistools.so` for Linux riscv64 under Docker:
There is no Azure Linux container for RISC-V so use the standard Ubuntu cross build container used for e.g. dotnet/runtime.
```
docker run -it --rm --entrypoint /bin/bash -v ~/git/jitutils:/opt/code -w /opt/code mcr.microsoft.com/dotnet-buildtools/prereqs:ubuntu-22.04-cross-riscv64
apt install libtinfo5

# If you haven't built llvm-tblgen in step 5, you can do so in the same docker (pass "/" as crossrootfs).
./build-tblgen.sh linux-x64 /

# Now, the main course
export PATH=$(pwd)/bin:$PATH
./build-coredistools.sh linux-riscv64 /crossrootfs/riscv64
```

## Packaging

The `Microsoft.NETCore.CoreDisTools` package is built with [Arcade](https://github.com/dotnet/arcade) from
[src/coredistools/pkg/Microsoft.NETCore.CoreDisTools.proj](../src/coredistools/pkg/Microsoft.NETCore.CoreDisTools.proj).
It packs the binaries from `artifacts/<rid>/bin`, which is where the build scripts above put them. The package version
comes from `VersionPrefix` and `PreReleaseVersionLabel` in [eng/Versions.props](../eng/Versions.props).

To pack locally once the binaries for all RIDs are in `artifacts/<rid>/bin`:
```
./eng/common/build.sh --restore --build --pack --configuration Release
```
(`eng\common\build.cmd -restore -build -pack -configuration Release` on Windows.) The package is written to `artifacts/packages/Release/Shipping`.
To pack only the RIDs you have built, for testing, add e.g. `/p:CoreDisToolsPackRids=osx-arm64`.

## CI and official builds

- [coredistools.yml](../coredistools.yml) is the public pipeline that validates PRs and commits to `main`. It builds all
  RIDs and packs the package; signing is a dry run.
- [eng/pipelines/coredistools-official.yml](../eng/pipelines/coredistools-official.yml) is the official pipeline in
  dnceng/internal. It uses the 1ES pipeline templates, fetches LLVM from the internal `dotnet-llvm-project` mirror,
  signs the binaries and the package, and publishes the build to Maestro. Packages flow to the feeds of the Maestro
  channels the repository is assigned to (`.NET Core Tooling Dev`, i.e. the `dotnet-tools` feed).

Both pipelines share the jobs in [eng/pipelines/templates/coredistools-jobs.yml](../eng/pipelines/templates/coredistools-jobs.yml).
