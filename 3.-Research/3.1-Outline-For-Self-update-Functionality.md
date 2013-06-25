## Update mechanism

__TODO__: make this document intelligable

_Idea_: could the ipkg tool play a major part here? just releasing a new ipkg at the feed url then would be enough. just need a way to rollback..but ipkg can probably take care of that too

- create a rigid versioning system
- server-side script to report available versions (scans directory and reports back versions available in xml/json/plain)
- reported versions translate to archives and checksums (e.g. ?.tar.gz and ?.md5sum)
- all code must be contained within one directory, symlinks to place 'hooks' within the system
- updating should not only install/overwrite new files or symlinks but also remove old ones
- updater keeps at least the last-known-good version to rollback to
- the updater is part of the system; in case it gets broken accidentally there should be a command-line option (e.g. through fail-safe) to restore a previous version (or immediately fetch a new debugged one)
- (!) a fallback webupdater in case of booting trouble might be good to have
- create deploy script (included in release package; should probably work incrementally?)

