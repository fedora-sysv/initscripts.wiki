As part of the cleanup efforts in initscripts package, there are several files that should be either completely removed (because they are no longer relavant, etc.), or moved to different (and more relevant) packages.

Many of the files end up in initscripts before, because they were needed for Fedora distribution, and nobody cared much about where they should really belong. If we want to move forward with our plans for initscripts, we need to solve these files first.

Since not all of the files might have a good package candiate where they should be moved, we expect to create a new package for Fedora/RHEL, where files like it should live. The work name for this package should be `randc` (read *random crap*) for now.

## Files to be removed completely
 * ChangeLog - created automatically in Makefile: https://github.com/fedora-sysv/initscripts/blob/master/Makefile#L90 - this is no longer needed, since we have `git log` for these purposes
 * 

