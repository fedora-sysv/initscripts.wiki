As part of the cleanup efforts in initscripts package, there are several files that should be either completely removed (because they are no longer relavant, etc.), or moved to different (and more relevant) packages.

Many of the files end up in initscripts before, because they were needed for Fedora distribution, and nobody cared much about where they should really belong. If we want to move forward with our plans for initscripts, we need to solve these files first.

Another reason to make this change is to remove some dependencies of other packages on initscripts. Preferably, we would like to get to a point in the future, where the initscripts package could be uninstalled for the users that wish to do so (on their own risk).

Since not all of the files might have a good package candiate where they should be moved, we expect to create a new package for Fedora/RHEL, where files like it should live. The work name for this package should be `randc` (read *random crap*) for now.

## Files to be removed completely
 * **ChangeLog** - created automatically in [Makefile](https://github.com/fedora-sysv/initscripts/blob/master/Makefile#L90) - this is no longer needed (use `git log` for these purposes)
 * [NetworkManager/dispatcher.d/00-netreport](https://github.com/fedora-sysv/initscripts/blob/master/NetworkManager/dispatcher.d/00-netreport) | [src/netreport.c](https://github.com/fedora-sysv/initscripts/blob/master/src/netreport.c) | [src/netreport.1](https://github.com/fedora-sysv/initscripts/blob/master/src/netreport.1) | [initscripts.tmpfiles.d](https://github.com/fedora-sysv/initscripts/blob/master/initscripts.tmpfiles.d) - the `netreport` concept is quite outdated, and IMHO not sane to use at all
* [examples/networking/](https://github.com/fedora-sysv/initscripts/tree/master/examples/networking) - examples here can be misleading, because they are not comprehensive enough (IMHO they are quite useless)
* [changes.ipv6](https://github.com/fedora-sysv/initscripts/blob/master/changes.ipv6) - 15 years old "changelog" for IPv6
* [ipv6-6to4.howto](https://github.com/fedora-sysv/initscripts/blob/master/ipv6-6to4.howto) - 15 years old tutorial for 6to4 setup
* [ipv6-tunnel.howto](https://github.com/fedora-sysv/initscripts/blob/master/ipv6-tunnel.howto) - 16 years old tutorial for IPv6 tunnel
* [sysvinitfiles](https://github.com/fedora-sysv/initscripts/blob/master/sysvinitfiles) - we tell everybody to use `systemd`'s unit files if needed, we really shouldn't ship old tutorial on writing SysV init files
* [sys-unconfig](https://github.com/fedora-sysv/initscripts/blob/master/sys-unconfig) - from what I have been told, this is concept has been obsoleted, and using this script is potentionally dangerous
* [src/consoletype.c](https://github.com/fedora-sysv/initscripts/blob/master/src/consoletype.c) | [consoletype.1](https://github.com/fedora-sysv/initscripts/blob/master/src/consoletype.1) - this has been used only by [lang.sh](https://github.com/fedora-sysv/initscripts/blob/master/lang.sh) & [lang.csh](https://github.com/fedora-sysv/initscripts/blob/master/lang.csh) files, and it should be OK to use `tty` instead in those files. However, it's possible people are still using it, so we have to be ready to bring it back if necessary. (Maybe issue a transition period with deprecation warning?)
* [src/genhostid.c](https://github.com/fedora-sysv/initscripts/blob/master/src/genhostid.c) | [src/genhostid.1](https://github.com/fedora-sysv/initscripts/blob/master/src/genhostid.1) - the `/etc/hostid` has been superseeded with `systemd`'s `/etc/machine-id`.
* [src/ifup.8](https://github.com/fedora-sysv/initscripts/blob/master/src/ifup.8)
* [src/usleep.c](https://github.com/fedora-sysv/initscripts/blob/master/src/usleep.c) | [src/usleep.1](https://github.com/fedora-sysv/initscripts/blob/master/src/usleep.1) - the `sleep` utility now supports microseconds as well. We have been displaying deprecation warning for last 2 Fedora releases, but some people might still rely on it.
* [src/shvar.c](https://github.com/fedora-sysv/initscripts/blob/master/src/shvar.c) | [src/shvar.h](https://github.com/fedora-sysv/initscripts/blob/master/src/shvar.h) - no longer used by anything in initscripts
* [po/xgettext_sh](https://github.com/fedora-sysv/initscripts/blob/master/po/xgettext_sh) - hopefully it should be enough to use [po/xgettext_sh.py](https://github.com/fedora-sysv/initscripts/blob/master/po/xgettext_sh.py) only

## Files to be moved into different packages:
* [adjtime](https://github.com/fedora-sysv/initscripts/blob/master/adjtime) - this will be moved into `util-linux`, because it is needed only by `hwclock` (part of `util-linux`)
* [lang.sh](https://github.com/fedora-sysv/initscripts/blob/master/lang.sh) | [lang.csh](https://github.com/fedora-sysv/initscripts/blob/master/lang.csh) - these should be moved into `setup` package (see [fedora-devel](https://lists.fedoraproject.org/archives/list/devel@lists.fedoraproject.org/thread/GO6XPSITG3YQELYT3LCO3KSQJH4MYOBP/) mailing list why we still need it in Fedora) - NOTE: We should check other distros about how they deal with locale issues.
* [networks](https://github.com/fedora-sysv/initscripts/blob/master/networks) - this should be moved into `setup` package, and it's [man page](http://man7.org/linux/man-pages/man5/networks.5.html) should be added as well
* [src/sushell](https://github.com/fedora-sysv/initscripts/blob/master/src/sushell) - we are waiting for a word from SELinux guys, if is still needed or if we can just drop. If it is still needed, then this should be moved into `selinux` package.


* [src/usernetctl.c](https://github.com/fedora-sysv/initscripts/blob/master/src/usernetctl.c) | [src/usernetctl.c](https://github.com/fedora-sysv/initscripts/blob/master/src/usernetctl.c) - these will be moved into a new separate (sub)package called `network-scripts`
