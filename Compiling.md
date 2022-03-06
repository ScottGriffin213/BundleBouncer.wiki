# Compiling BundleBouncer

This project is a mess of different buildsystems, so buckle up.

## Note

This project is currently built on Windows 10 Pro.  If you build this on Linux/OSX and your PC catches fire, don't say you weren't warned.

## Dependencies

1. Install .NET 5 and make sure `dotnet` is in PATH.
1. Install a Java JRE and make sure `JAVA_HOME` is set.
1. Install Gradle.
1. Install Python 3.9 and make sure python is in `PATH`.
1. Install Visual Studio 2019 Build Tools.
1. Run `pip install poetry` as a user with global permissions.

## Cloning the Repo

We use git for tracking our code changes.

1. Open a shell and run `git clone --recursive https://github.com/ScottGriffin213/BundleBouncer.git BundleBouncer` to check out BundleBouncer from GitHub to a directory called `BundleBouncer`.

## Configuring the buildsystem

We need to tell build.py and friends where all these tools were installed to. 

1. Open up a console in the BundleBouncer project.
1. Run `poetry shell` to get a virtualenv ready to go and a shell within that virtualenv opened.
1. Run `python devtools/configure.py --auto-detect --vrchat="C:\Path\To\VRChat\" --cmake="C:\Path\to\cmake.exe"

If you need to, finish configuring your project by using `devtools/configure.py`. Use the `--help` switch to see the other available commandline switches. This edits a file called `.buildcfg.yml` in your project.

## Building dnYara

We need to patch and compile dnYARA first so BundleBouncer can use it for signature matching.  You should only need to do this once.

1. Run `python devtools/buildDNYara.py`

## Building ILRepack and BundleBouncer

Currently we rebuild ILRepack and BundleBouncer in the same step.

1. Run `python devtools/build.py`.

You can now open the solution in Visual Studio, or use the binaries in `dist`.