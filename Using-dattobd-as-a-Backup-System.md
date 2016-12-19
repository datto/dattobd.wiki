### Introduction

These are step-by-step instructions for implementing the dattobd driver and tools as a simple backup system. The base system used is Gentoo, but this could be adapted to work on any GNU/Linux distro.
***
#### Table of Contents
- [Compiling](#compiling)
- Installing
- initramfs
- init script
- Basic usage

***
#### Compiling<a name="compiling"></a>
`equery l dev-vcs/git || emerge -av dev-vcs/git`<br />
`git clone https://github.com/datto/dattobd`<br />
`cd dattobd`<br />
`cf="$(grep "CFLAGS" Makefile | cut -d" " -f4-) $(grep "^CFLAGS" /etc/portage/make.conf | cut -d'"' -f2)"`<br />
`sed -i "/CCFLAGS =/c\export CCFLAGS = $cf" Makefile`<br />
`sed -i "s/usr\/local/usr/" Makefile`<br />
`make all`<br />