<p align=center>
  <a href="https://ReactOS.org/">
    <img alt="Windows Northwood" src="https://ReactOS.org/wiki/images/0/02/ReactOS_logo.png">
  </a>
</p>


## A QUICK REMINDER
THIS PROJECT IS NOT MADE WITH AI. IT IS NOT VIBE-CODED AND WILL NEVER BE.

## What is Windows Northwood?

Windows™ Northwood is an Open Source effort to develop a quality operating system that is compatible with applications and drivers written for the Microsoft® Windows™ NT family of operating systems (NT4, 2000, XP, 2003, Vista, 7), built on ReactOS.

The goal of the Windows Northwood project is to try and make it look like Windows 8 from GMM's Alternate Windows Timeline, while also having some quality of life improvements.

The code of Windows Northwood is licensed under [GNU GPL 2.0](https://github.com/CashcaterAlt/Windows Northwood/blob/master/COPYING).

### Product quality warning

**Windows Northwood is currently an Alpha quality operating system.** This means that Windows Northwood is under heavy development and you have to be ready to encounter some problems. Different things may not work well and it can corrupt the data present on your hard disk. It is HIGHLY recommended to test Windows Northwood on a virtual machine or on a computer with no sensitive or critical data!

## Building

![Build](https://github.com/CashcaterAlt/Windows Northwood/workflows/Build/badge.svg) [![rosbewin.badge]][rosbewin.link] [![rosbeunix.badge]][rosbeunix.link] [![coverity.badge]][coverity.link]

To build the system it is strongly advised to use the _Windows Northwood Build Environment (RosBE)._
Up-to-date versions for Windows and for Unix/GNU-Linux are available from our download page at: ["Build Environment"](https://Windows Northwood.org/wiki/Build_Environment).

Alternatively one can use Microsoft Visual C++ (MSVC) version 2019+. Building with MSVC is covered here: ["Visual Studio or Microsoft Visual C++"](https://ReactOS.org/wiki/CMake#Visual_Studio_or_Microsoft_Visual_C.2B.2B).

See ["Building Windows Northwood"](https://ReactOS.org/wiki/Building_Windows Northwood) article for more details.

### Binaries

To build Windows Northwood you must run the `configure` script in the directory you want to have your build files. Choose `configure.cmd` or `configure.sh` depending on your system. Then run `ninja <modulename>` to build a module you want or just `ninja` to build all modules.

### Bootable images

To build a bootable CD image run `ninja bootcd` from the build directory. This will create a CD image with a filename `bootcd.iso`.

You can always download fresh binary builds of bootable images from the ["Daily builds"](https://Windows Northwood.org/getbuilds/) page.

## Installing

By default, Windows Northwood currently can only be installed on a machine that has a FAT16 or FAT32 partition as the active (bootable) partition.
The partition on which Windows Northwood is to be installed (which may or may not be the bootable partition) must also be formatted as FAT16 or FAT32.
Windows Northwood Setup can format the partitions if needed.

Starting with 0.4.10, Windows Northwood can be installed using the BtrFS file system. But consider this as an experimental feature and thus regressions not triggered on FAT setup may be observed.

To install Windows Northwood from the bootable CD distribution, extract the archive contents. Then burn the CD image, boot from it, and follow the instructions.

See ["Installing Windows Northwood"](https://Windows Northwood.org/wiki/Installing_Windows Northwood) Wiki page or [INSTALL](INSTALL) for more details.

## Testing

If you discover a bug in Windows Northwood search on JIRA first - it might be reported already. If not report the bug providing logs and as much information as possible.

See ["File Bugs"](https://Windows Northwood.org/wiki/File_Bugs) for a guide.

__NOTE:__ The bug tracker is _not_ for discussions. Please use our [official chat](https://chat.Windows Northwood.org/) or our [forum](https://Windows Northwood.org/forum/).

## Contributing  [![prwelcome.badge]](https://Windows Northwood.org/wiki/Commiting_Changes)

We are always looking for developers! Check [how to contribute](CONTRIBUTING.md) if you are willing to participate.

__Legal notice__: If you have seen proprietary Microsoft Windows source code (including but not limited to the leaked Windows NT 3.5, NT 4, 2000 source code and the Windows Research Kernel), your contribution won't be accepted because of potential copyright violation.

__AI tools__: Write PR descriptions and commit messages yourself, and label any other AI-generated text. See [details](CONTRIBUTING.md#ai-generated-communication).

Try out cloud-based Windows Northwood development using Gitpod and Docker:

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/Windows Northwood/Windows Northwood)

You can also support Windows Northwood by [donating](https://Windows Northwood.org/donate/)! We rely on our backers to maintain our servers and accelerate development by [hiring full-time devs](https://Windows Northwood.org/contributing/#paid-jobs).

## More information

Windows Northwood is a Free and Open Source operating system based on the Windows architecture,
providing support for existing applications and drivers, and an alternative to the current dominant consumer operating system.

It is not another wrapper built on Linux, like WINE. It does not attempt or plan to compete with WINE; in fact, the user-mode part of Windows Northwood is almost entirely WINE-based and our two teams have cooperated closely in the past.

Windows Northwood is also not "yet another OS". It does not attempt to be a third player like any other alternative OS out there. People are not meant to uninstall Linux and use Windows Northwood instead; Windows Northwood is a replacement for Windows users who want a Windows replacement that behaves just like Windows.

More information is available at: [Windows Northwood.org](https://Windows Northwood.org/).

Also see the [media/doc](/media/doc/) subdirectory for some sparse notes.

## Who is responsible

Active devs are listed as members of [GitHub organization](https://github.com/orgs/Windows Northwood/people).
See also the [CREDITS](CREDITS) file for others.

## Code mirrors

The main development is done on [GitHub](https://github.com/Windows Northwood/Windows Northwood). We have an [alternative mirror](https://git.Windows Northwood.org/?p=Windows Northwood.git) in case GitHub is down.

There is also an obsolete [SVN archive repository](https://svn.Windows Northwood.org/Windows Northwood/) that is kept for historical purposes.

[coverity.badge]:   https://scan.coverity.com/projects/205/badge.svg?flat=1
[rosbewin.badge]:   https://img.shields.io/badge/RosBE_Windows-2.2.1-0688CB.svg
[rosbeunix.badge]:  https://img.shields.io/badge/RosBE_Unix-2.2.1-0688CB.svg
[prwelcome.badge]:  https://img.shields.io/badge/PR-welcome-0688CB.svg

[coverity.link]:    https://scan.coverity.com/projects/205
[rosbewin.link]:    https://sourceforge.net/projects/Windows Northwood/files/RosBE-Windows/i386/2.2.1/
[rosbeunix.link]:   https://sourceforge.net/projects/Windows Northwood/files/RosBE-Unix/2.2.1/
