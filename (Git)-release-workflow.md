## Branches
- master (default)
   - there happens recent development
- maint-X.Y
   - the recent stable release, with cherry-picked bugfixes from master, which are qualified for the next point release

- Changes in the NEWS file can't be cherry-picked always, this needs to be backported manually 

## Pull Requests
- based against master

## Releases
- New major releases (X.Y) are released from master branch
- New point releases (X.Y.Z) are released from maint-X.Y branch