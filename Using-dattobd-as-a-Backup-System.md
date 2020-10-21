### Introduction

These are step-by-step instructions for implementing the dattobd driver and tools as a simple backup system. The base system used is Gentoo, but this could be adapted to work on any GNU/Linux distro.
***

### Note

I've attempted to make these steps as programmatic as possible, however please review them to ensure they actually work on your specific system, as each is different. You may need to adapt them to your circumstances.
***

#### Table of Contents
- [Compiling](#compiling)
- [Installing](#installing)
- [Custom initramfs](#initramfs)
- [The init script](#initscript)
- [Preparing the system for first use](#firstuse)
- [Notes](#notes)

***
#### Compiling<a name="compiling"></a>
`mkdir ~/tmp`<br />
`cd ~/tmp`<br />
`equery l dev-vcs/git || emerge -av dev-vcs/git`<br />
`git clone https://github.com/datto/dattobd`<br />
`cd dattobd`<br />
`cf="$(grep "CFLAGS" Makefile |\`<br />&nbsp;&nbsp;&nbsp;`cut -d" " -f4-) $(grep "^CFLAGS" /etc/portage/make.conf |\`<br />&nbsp;&nbsp;&nbsp;`cut -d'"' -f2)"`<br />
`sed -i "/CCFLAGS =/c\export CCFLAGS = $cf" Makefile`<br />
`sed -i "s/usr\/local/usr/" Makefile`<br />
`make all`<br />
`strip --strip-debug src/dattobd.ko`<br />
`strip --strip-unneeded app/dbdctl`<br />
`strip --strip-unneeded utils/update-img`<br />
`strip --strip-unneeded lib/libdattobd.so.0`<br />

***
#### Installing<a name="installing"></a>
`make install`<br />
`mkdir -p /lib/modules/$(uname -r)/misc`<br />
`cp src/dattobd.ko /lib/modules/$(uname -r)/misc`<br />
`depmod -a`<br />
`bzip2 -9 doc/*.8`<br />
`cp doc/*.bz2 /usr/share/man/man8`<br />

***
#### Custom initramfs<a name="initramfs"></a>
`mkdir -p ~/tmp/initramfs`<br />
`cd ~/tmp/initramfs`<br />
`myinitramfs=$(cat /boot/grub/grub.conf |\`<br />&nbsp;&nbsp;&nbsp;`grep initrd |\`<br />&nbsp;&nbsp;&nbsp;`grep "$(uname -r)" |\`<br />&nbsp;&nbsp;&nbsp;`cut -d'/' -f2)`<br />
`mycompressor=$(file "/boot/$myinitramfs" |\`<br />&nbsp;&nbsp;&nbsp;`grep -o ":.*compressed" |\`<br />&nbsp;&nbsp;&nbsp;`cut -d' ' -f2)`<br />
`$mycompressor -cd "/boot/${myinitramfs}" | cpio -i -d -H newc --no-absolute-filenames`<br />
`mkdir -p ./lib/modules/$(uname -r)/misc`<br />
`cp ~/tmp/dattobd/src/dattobd.ko ./lib/modules/$(uname -r)/misc`<br />
`depmod -b . $(uname -r)`<br />
`echo "dattobd" > ./etc/modules/dattobd`<br />
`cp ~/tmp/dattobd/lib/libdattobd.so.0 ./usr/lib`<br />
`cd ./usr/lib`<br />
`ln -s libdattobd.so.0 libdattobd.so`<br />
`cd ../..`<br />
`cp ~/tmp/dattobd/app/dbdctl ./usr/bin`<br />
`myroot=$(mount | grep "on / " | cut -d' ' -f1)`<br />
`sed -i '/mopts="\$.mopts.,\$.REAL_ROOTFLAGS."/a \ \ \ \ good_msg "Starting Datto CBT"\n\ \ \ \ modprobe dattobd\n\ \ \ \ dbdctl reload-snapshot $myroot /.datto1 0' ./etc/initrd.d/00-rootdev.sh`<br />
`find . -print0 | cpio --null -ov --format=newc | $mycompressor -9 > /boot/${myinitramfs}`<br />

***
#### $EDITOR /etc/init.d/datto_sync<a name="initscript"></a>
`#!/sbin/openrc-run`<br />
`# $Id$`<br /><br />
`imagefile="/mnt/backup/system.dd"`<br /><br />
`depend() {`<br />
&nbsp;`use logger`<br />
&nbsp;`need localmount`<br />
`}`<br /><br />
`start() {`<br />
&nbsp;`einfo "Starting Datto CBT"`<br />
&nbsp;`update-img /dev/datto0 /.datto0 "$imagefile"`<br />
&nbsp;`rm -f /.datto0`<br />
&nbsp;`dbdctl transition-to-incremental 0`<br />
`}`<br /><br />
`stop() {`<br /><br />
&nbsp;`dattomode=$(cat /proc/datto-info | \`<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`grep state | \`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`sed 's/^.*: //')`<br /><br />
&nbsp;`if [ $dattomode -eq 3 ]`<br />
&nbsp;&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`einfo "Datto CBT is already in snapshot mode"`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`exit 0`<br />
&nbsp;`fi`<br /><br />
&nbsp;`newcow=0`<br />
&nbsp;`oldcow=$(cat /proc/datto-info | \`<br />
&nbsp;&nbsp;`grep cow_file | \`<br />
&nbsp;&nbsp;`grep -o -e "datto." | \`<br />
&nbsp;&nbsp;`sed 's/datto//')`<br />
&nbsp;`if [ $oldcow -eq 0 ]`<br />
&nbsp;&nbsp;`then`<br />
&nbsp;&nbsp;`newcow=1`<br />
&nbsp;`fi`<br /><br />
&nbsp;`if [ $newcow -eq 0 ]`<br />
&nbsp;&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`dbdctl transition-to-snapshot /.datto${newcow} 0`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`update-img /dev/datto0 /.datto${oldcow} "$imagefile"`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`rm -f /.datto${oldcow}`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`dbdctl transition-to-incremental 0`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`dbdctl transition-to-snapshot /.datto${oldcow} 0`<br />
&nbsp;&nbsp;`else`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`dbdctl transition-to-snapshot /.datto${newcow} 0`<br />
&nbsp;`fi`<br />
&nbsp;`einfo "Datto CBT is now in snapshot mode"`<br />
`}`<br />
***
`chmod +x /etc/init.d/datto_sync`<br />
`rc-update add datto_sync default`

***
#### Preparing the system for first use<a name="firstuse"></a>

`equery l sys-apps/bar || emerge -av sys-apps/bar`<br />
`myroot=$(mount | grep "on / " | cut -d' ' -f1)`<br />
`imagesize=$(df -h |\`<br />
&nbsp;&nbsp;&nbsp;`grep $myroot |\`<br />
&nbsp;&nbsp;&nbsp;`sed "s~^$myroot *~~" |\`<br />
&nbsp;&nbsp;&nbsp;`cut -d' ' -f1 |\`<br />
&nbsp;&nbsp;&nbsp;`tr '[:upper:]' '[:lower:]')`<br />
`imagefile="/mnt/backup/system.dd"`<br />
`dbdctl setup-snapshot $myroot /.datto0 0`<br />
`dd if=/dev/datto0 ibs=4k | bar -s ${imagesize} | dd of=$imagefile obs=4k`<br />
`dbdctl transition-to-incremental 0`<br />
`dbdctl transition-to-snapshot /.datto1 0`<br />
`rc-service datto_sync start`<br />

***
#### Notes<a name="notes"></a>

That's it.

From that point on, the system will automatically do an incremental backup of the root device every time you reboot or shut down.

Be aware that both the initramfs and system initscript expect the dattobd device to be in snapshot mode, and the current COW to be named "/.datto1" (specifically numbered "1"), or else it won't work, you will lose your snapshot and have to start again with a new full backup.

However, the initscript is designed to ensure that this is set correctly during shutdown, regardless of the current state of the driver or the current numbering of the COW (as long as it is currently in active incremental or snapshot state at the time, which it should be unless you've manually intervened).

If you want to perform manual incremental backups during each session (perhaps you rarely reboot), then you can use the following script:

`$EDITOR /usr/local/sbin/datto_incremental_backup`<br /><br />
***
`#!/bin/sh`<br /><br />
`source_uuid="c0de1f3d-ecf8-4326-9417-907fd081475b"`<br />
`mountdir="/mnt/backup"`<br />
`imagefile="/mnt/backup/system.dd"`<br /><br />
`# Test source`<br />
`if [ ! -b "/dev/disk/by-uuid/${source_uuid}" ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error source device \"$source_uuid\" does not exist"`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
`fi`<br /><br />
`# Test destination`<br />
`mount | grep -o "$mountdir" >/dev/null 2>&1`<br />
`if [ $? -ne 0 ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`mount "$mountdir" >/dev/null 2>&1`<br />
&nbsp;&nbsp;&nbsp;`if [ $? -ne 0 ]`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error: backup storage \"$mountdir\" is not mounted"`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
&nbsp;&nbsp;&nbsp;`fi`<br />
`elif [ ! -e "$imagefile" ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error: backup image file \"$imagefile\" does not exist"`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
`fi`<br /><br />
`file "$imagefile" | \`<br />
&nbsp;&nbsp;&nbsp;`sed -e 's/.*UUID=//' -e 's/,.*//' | \`<br />
&nbsp;&nbsp;&nbsp;`grep "$source_uuid" >/dev/null 2>&1`<br />
`if [ $? -ne 0 ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error: \"$imagefile\" is not a backup of \"$source_uuid\""`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
`fi`<br /><br />
`# Test CBT`<br />
`if [ ! -e /proc/datto-info ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error: Datto CBT is not running"`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
`elif [ $(($(cat /proc/datto-info | grep state | cut -d':' -f2)-0)) -ne 2 ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`echo "Error: Datto CBT is not tracking changes"`<br />
&nbsp;&nbsp;&nbsp;`exit 1`<br />
`fi`<br /><br />
`newcow=0`<br />
`oldcow=$(cat /proc/datto-info | \`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`grep cow_file | \`<br />
&nbsp;`grep -o -e "datto." | \`<br />
&nbsp;`sed 's/datto//')`<br />
`if [ $oldcow -eq 0 ]`<br />
&nbsp;`then`<br />
&nbsp;&nbsp;&nbsp;`newcow=1`<br />
`fi`<br /><br />
`dbdctl transition-to-snapshot /.datto${newcow} 0`<br />
`update-img /dev/datto0 /.datto${oldcow} "$imagefile"`<br />
`rm -f /.datto${oldcow}`<br />
`dbdctl transition-to-incremental 0`<br />
***
Then ensure that "source_uuid" is set correctly for the root device:

`mydev=$(mount | grep "on / " | cut -d' ' -f1 | cut -d'/' -f3)`<br />
`myuuid=$(ls -l /dev/disk/by-uuid | grep $mydev | cut -d' ' -f9)`<br />
`sed -i "s/^source_uuid.*/source_uuid=\"$myuuid\"/" /usr/local/sbin/datto_incremental_backup`<br />
`chmod +x /usr/local/sbin/datto_incremental_backup`<br />
***
You can now manually run datto_incremental_backup whenever you want to backup, or even add it to cron for periodic automatic backups.
