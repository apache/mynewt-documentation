Installing the Cross Tools for ARM
==================================

.. contents::
  :local:
  :depth: 2

This page shows you how to install the tools to build, run, and debug
Mynewt OS applications that run on supported ARM target boards. It shows
you how to install the following tools on Mac OS, Linux and Windows:

-  ARM cross toolchain to compile and build Mynewt applications for the
   target boards.
-  Debuggers to load and debug applications on the target boards.

Installing the ARM Cross Toolchain
----------------------------------

Arm maintains a pre-built GNU toolchain (Arm GNU Toolchain) with gcc and
gdb targeted at embedded Arm processors, including the Cortex-M processor
families. Mynewt OS is built and tested in continuous integration with
Arm GNU Toolchain version 15.2.Rel1. We recommend that you install a
recent release of the Arm GNU Toolchain for the ``arm-none-eabi`` target.

Pre-built packages for Mac OS, Linux and Windows are available from the
`Arm GNU Toolchain downloads page
<https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads>`__.

Installing the ARM Toolchain For Mac OS X
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Download the macOS package (``arm-none-eabi`` target) for your host
architecture from the Arm GNU Toolchain downloads page and install it.
Add the ``bin`` directory of the installed toolchain to your **PATH** and
check that the toolchain is found:

.. code-block:: console

    $ arm-none-eabi-gcc --version
    $ arm-none-eabi-gdb --version

Installing the ARM Toolchain For Linux
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Download the Linux tarball (``arm-none-eabi`` target) for your host
architecture from the Arm GNU Toolchain downloads page, extract it, for
example into **/opt**, and add its ``bin`` directory to your **PATH**.

Alternatively, most Linux distributions provide a packaged toolchain. For
example, on a Debian-based distribution:

.. code-block:: console

    $ sudo apt-get install gcc-arm-none-eabi gdb-multiarch

**Note:** The Mynewt debug scripts use ``arm-none-eabi-gdb`` if it is
available and fall back to ``gdb-multiarch`` otherwise.

Check that the toolchain is found:

.. code-block:: console

    $ arm-none-eabi-gcc --version

Installing the ARM Toolchain for Windows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Download the Windows installer (``arm-none-eabi`` target) from the
    Arm GNU Toolchain downloads page and run it to install
    arm-none-eabi-gcc and arm-none-eabi-gdb.

    **Notes:**

    - Check the ``Add path to environment variable`` option before you click the ``Finish`` button for the installation.

#.  Check that you are using the installed versions
    arm-none-eabi-gcc and arm-none-eabi-gdb. Open a MinGW terminal and run
    the ``which`` commands.

    **Note:** You must start a new MinGW terminal to inherit the new
    **Path** values.

    .. code-block:: console

        $ which arm-none-eabi-gcc
        $ which arm-none-eabi-gdb

Installing the Debuggers
------------------------

Mynewt uses, depending on the board, either the OpenOCD or SEGGER J-Link
debuggers.

Installing the OpenOCD Debugger
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

OpenOCD (Open On-Chip
Debugger) is open-source software that allows your computer to interface
with the JTAG debug connector on a variety of boards. A JTAG connection
lets you debug and test embedded target devices. For more on OpenOCD go
to http://openocd.org.

OpenOCD version 0.10.0 with nrf52 support is required. A binary for this
version is available to download for Mac OS, Linux, and Windows.

Installing OpenOCD on Mac OS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Install latest OpenOCD from Homebrew:

.. code-block:: console

        $ brew update
        $ brew install open-ocd --HEAD

#.  Check the OpenOCD version you are using:

    .. code-block:: console

        $ which openocd
        /usr/local/bin/openocd

        $ openocd -v
        Open On-Chip Debugger 0.10.0
        Licensed under GNU GPL v2
        For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html

    You should see version: **0.10.0+dev-<latest#>**.

Installing OpenOCD on Linux
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Download the `binary tarball for
    Linux <https://github.com/runtimeco/openocd-binaries/raw/master/openocd-bin-0.10.0-Linux.tgz>`__

#.  Change to the root directory:

    .. code-block:: console

        $ cd /

#.  Untar the tarball and install into **/usr/local/bin**. You
    will need to replace **~/Downloads** with the directory that the
    tarball is downloaded to.

    **Note:** You must specify the -p option for the tar command.

    .. code-block:: console

        $ sudo tar -xpf ~/Downloads/openocd-bin-0.10.0-Linux.tgz

#.  Check the OpenOCD version you are using:

    .. code-block:: console

        $ which openocd
        /usr/local/bin/openocd
        $ openocd -v
        Open On-Chip Debugger 0.10.0
        Licensed under GNU GPL v2
        For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html

    You should see version: **0.10.0**.

    If you see any of these error messages:

    -  openocd: error while loading shared libraries: libhidapi-hidraw.so.0:
       cannot open shared object file: No such file or directory

    -  openocd: error while loading shared libraries: libusb-1.0.so.0:
       cannot open shared object file: No such file or directory

    run the following command to install the libraries:

    .. code-block:: console

        $ sudo apt-get install libhidapi-dev:i386

Installing OpenOCD on Windows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#.  Download the `binary zip file for
    Windows <https://github.com/runtimeco/openocd-binaries/raw/master/openocd-0.10.0.zip>`__.

#.  Extract into the **C:\\openocd-0.10.0** folder.

#.  Add the path: **C:\\openocd-0.10.0\\bin** to your Windows User
    **Path** environment variable. Note: You must add **bin** to the path.

#.  Check the OpenOCD version you are using. Open a new MinGW
    terminal and run the following commands:

    **Note:** You must start a new MinGW terminal to inherit the new
    **Path** values.

    .. code-block:: console

        $ which openocd
        /c/openocd-0.10.0/bin/openocd
        $ openocd -v
        Open On-Chip Debugger 0.10.0
        Licensed under GNU GPL v2
        For bug reports, read
                http://openocd.org/doc/doxygen/bugs.html

    You should see version: **0.10.0**.

Installing SEGGER J-Link
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can download and install Segger J-LINK Software and documentation pack from
`SEGGER <https://www.segger.com/jlink-software.html>`__.

**Note:** On Windows, perform the following after the installation:

-  Add the installation destination folder path to your Windows user
   **Path** environment variable. You do not need to add **bin** to the
   path.
-  Open a new MinGW terminal to inherit the new **Path** values.
