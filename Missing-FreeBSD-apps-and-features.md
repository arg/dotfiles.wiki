### Bhyve: GPU passthrough

* ROM emulation is required: https://reviews.freebsd.org/D33129
* "Abandoned" (AMD): https://reviews.freebsd.org/D27456
* Nvidia?

### SMB mount

* "mount_smbfs offers	support	for SMB/CIFS/SMB1": https://www.freebsd.org/cgi/man.cgi?mount_smbfs(8)
* NFS + KRB as an alternative

### Docker

* Abandoned patch: https://reviews.freebsd.org/D21570
* "Closed Feedback Timeout": https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=258284
* Bhyve a Linux VM instead
* Jails ≠ Docker

### Steam

* Some work done: https://www.freshports.org/games/linux-steam-utils/

### Slack

* Use browser: https://freebsdfoundation.org/blog/status-of-online-conference-software-on-freebsd/

### Zoom

* Use browser: https://freebsdfoundation.org/blog/status-of-online-conference-software-on-freebsd/
* "Sound doesn't yet work": https://www.freshports.org/net-im/zoom/
  * Because of https://devforum.zoom.us/t/please-support-oss-open-sound-system-as-an-audio-backend/30623

### Synology Drive

* Not a chance :facepalm:
* Use NFS, Rsync or Syncthing instead

### Ledger Live

* Anything? https://github.com/LedgerHQ/ledger-live-desktop/issues?q=freebsd

### DOSBox-X

* We may have a chance: https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=258919