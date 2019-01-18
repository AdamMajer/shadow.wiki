Add support for subvolumes

### useradd
  - `--btrfs-home-subvolume` - create a subvolume iff `/home` is on btrfs

### userdel
  - remove subvolume iff `/home/{user}` is a subvolume and deleting home directory
  - no switch required
