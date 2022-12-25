# Windows

## Environment

You will need the following tools to build Celeste from source.

* Microsoft Visual Studio
  * C++ command line build tools
  * CMake support
* CMake (https://cmake.org/download/)

You will need the following tools to build her dependencies.

* jom (https://download.qt.io/official_releases/jom/)
* Ninja (https://ninja-build.org)
* Perl (https://strawberryperl.com/releases.html)
* nasm (https://www.nasm.us)

### OpenSSL

* Obtain the `.zip` archive of the OpenSSL source and unpack it. (Choose a version of the source that is compatible with the version of Qt you are targeting.)
* Open a Visual Studio Native Tools command prompt and navigate to the directory you unpacked the source to.
* Execute the following:
  * Change `TOOLS_PATH` to match the path you unpacked `nasm` to.
  * Change `OPENSSL_INSTALL_PATH` to where you want to install the built binaries. (You will need this for building Qt.)

```
SET TOOLS_PATH=C:\bin
SET OPENSSL_INSTALL_PATH=C:\src\openssl-1.1.1q\output
SET PATH=%TOOLS_PATH%;%PATH%
perl Configure --prefix=%OPENSSL_INSTALL_PATH% --openssldir=%OPENSSL_INSTALL_PATH% VC-WIN64A
nmake
nmake install
```

### Qt

* Unpack `jom` and `ninja` to the same directory.
* Obtain the `.zip` archive of the Qt source for the Qt version you want to target and unpack it.
* Open Visual Studio Native Tools command prompt.
* Create a build directory, navigate to it, then execute the following:
  * Change `TOOLS_PATH` to match the path you unpacked `jom` to.
    * Note that you do not need to set `TOOLS_PATH` again if you have already set it from the OpenSSL building step above.
    * Do not include `%TOOLS_PATH%` in the `SET PATH` line below if you already did in the OpenSSL building step above.
  * Change `QT_SOURCE_PATH` to match the path you unpacked the Qt source to.
  * Change `QT_INSTALL_PATH` to match where you want to install the build Qt binaries.
  * Change `OPENSSL_INSTALL_PATH` to match the path to the _compiled binaries_ from the OpenSSL build in the previous step.
    * Note that you do not need to set `OPENSSL_INSTALL_PATH` again if you have already set it from the OpenSSL building step above.

```
SET TOOLS_PATH=C:\bin
SET QT_SOURCE_PATH=C:\src\qt-everywhere-src-6.3.1
SET QT_INSTALL_PATH=C:\src\qt6.3.1-x64d
SET OPENSSL_INSTALL_PATH=c:/src/openssl-1.1.1q/output
SET BUILD_TYPE=debug
SET PATH=%QT_SOURCE_PATH%\qtbase\bin;%QT_SOURCE_PATH%\gnuwin32\bin;%TOOLS_PATH%;%PATH%
%QT_SOURCE_PATH%\configure -prefix %QT_INSTALL_PATH% -opensource -%BUILD_TYPE% -no-pch -opengl dynamic -confirm-license -skip qtwebengine -skip qtwebview -skip qtwebchannel -skip qtdeclarative -skip qtquicktimeline -skip qtquick3d -skip qtdoc -skip qtlottie -skip qtmqtt -skip qtopcua -skip qtquick3dphysics -skip qtscxml -skip qtvirtualkeyboard -skip qtspatialaudio -skip qtquick -skip qtquickconfig -skip qtquicktest -skip qtqmlintegration -skip qtspeech -skip qtcharts -skip qt3d -no-sql-sqlite -no-sql-odbc -no-appstore-compliant -no-cups -no-dbus -openssl-linked -- -DOPENSSL_ROOT_DIR=%OPENSSL_INSTALL_PATH%
cmake --build . --parallel
cmake --install .
```

* Copy the `libcrypto` and `libssl` `.dll` files from your OpenSSL installation path to the `bin` sub folder of your Qt installation path.

## Celeste

* Clone the repository using `git`
* Open Powershell and navigate to the root of source tree.
* Run `pulsar-bootstrap.ps1` (You only need to do this once and only if you want to build the Pulsar plugin for OBS.)
* Launch Visual Studio
* From the `File` Menu, select `Open` -> `CMake`.
* Select `CMakeLists.txt` from the root of Celeste's source tree.
* From the `Configuration` drop-down, select `Manage Configurations`.
* Click `Edit JSON` on the top right of the new tab that opens.
* Add the following to the `cmakeCommandArgs` entry.
  * Adjust `DQt6_DIR` to match the `lib/cmake/Qt5` path under your Qt installation path.

```
-DQt6_DIR=c:/src/qt6.4.1-x64d/lib/cmake/Qt5 -DCMAKE_CXX_FLAGS=/MP
```

* Add an `environments` array  to the configurations object and add the following object to the array.
  * Adjust `PATH` to match the `bin` path under your Qt installation path.

```
{ "PATH": "c:/src/qt6.4.1-x64d/bin" }
```

Full JSON Example:

```
{
  "configurations": [
    {
      "name": "x64-Debug",
      "generator": "Ninja",
      "configurationType": "Debug",
      "inheritEnvironments": [ "msvc_x64_x64" ],
      "buildRoot": "${projectDir}\\out\\build\\${name}",
      "installRoot": "${projectDir}\\out\\install\\${name}",
      "cmakeCommandArgs": "-DQt6_DIR=c:/src/qt6.4.1-x64d/lib/cmake/Qt5 -DCMAKE_CXX_FLAGS=/MP",
      "buildCommandArgs": "",
      "ctestCommandArgs": "",
      "environments": [ { "PATH": "c:/src/qt6.4.1-x64d/bin" } ]
    }
  ]
}
```

* Click down arrow beside `Select Startup Item` and choose `Celeste.exe`.

You are now ready to modify, build, and run Celeste!

# Linux
