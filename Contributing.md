# Windows

## Environment

You will need the following tools to build Celeste from source.

* Microsoft Visual Studio
* CMake (https://cmake.org/download/)
* jom (https://download.qt.io/official_releases/jom/)
* Ninja (https://ninja-build.org)

### OpenSSL

### Qt

* Unpack `jom` and `ninja` to the same directory.
* Obtain the `.zip` archive of the Qt source for the Qt version you want to target and unpack it.
* Open Visual Studio Native Tools command prompt.
* Create a build directory, navigate to it, then execute the following:
  * Change `TOOLS_PATH` to match the path you unpacked `jom` to.
  * Change `QT_SOURCE_PATH` to match the path you unpacked the Qt source to.
  * Change `QT_INSTALL_PATH` to match where you want to install the build Qt binaries.
  * Change `OPENSSL_PATH` to match the path to the _compiled binaries_ from the OpenSSL build in the previous step.

```
SET TOOLS_PATH=C:\bin
SET QT_SOURCE_PATH=C:\src\qt-everywhere-src-6.3.1
SET QT_INSTALL_PATH=C:\src\qt6.3.1-x64d
SET OPENSSL_PATH=c:/src/openssl-1.1.1q/output
SET BUILD_TYPE=debug
SET PATH=%QT_SOURCE_PATH%\qtbase\bin;%QT_SOURCE_PATH%\gnuwin32\bin;%TOOLS_PATH%;%PATH%
%QT_SOURCE_PATH%\configure -prefix %QT_INSTALL_PATH% -opensource -%BUILD_TYPE% -no-pch -opengl dynamic -confirm-license -skip qtwebengine -skip qtwebview -skip qtwebchannel -skip qtdeclarative -skip qtquicktimeline -skip qtquick3d -skip qtdoc -skip qtlottie -skip qtmqtt -skip qtopcua -skip qtquick3dphysics -skip qtscxml -skip qtvirtualkeyboard -skip qtspatialaudio -skip qtquick -skip qtquickconfig -skip qtquicktest -skip qtqmlintegration -skip qtspeech -skip qtcharts -skip qt3d -no-sql-sqlite -no-sql-odbc -no-appstore-compliant -no-cups -no-dbus -openssl-linked -- -DOPENSSL_ROOT_DIR=%OPENSSL_PATH%
```

# Linux
