This page accumulates the knowledge and provides the rationale behind the restrictions implemented in the sample policy files.

Binary name               | Package      | Description | Proposed&nbsp;restriction | Rationale
:------------------------ | :----------- | :---------- | :------------------- | :--------
chage                     | shadow-utils | change user password expiry information | `chmod 0700` | The relaxed permission were originally given to the binary so users would be able to check when their password is going to be expired. On the majority of the systems, though, this functionality is not used.
chfn                      | util-linux   | change user's finger information | `chmod 0700` | This tool modifies `/etc/passwd` and updates user's information there.  On the majority of systems this functionality is not used.
chsh                      | util-linux   | change user's login shell | `chmod 0700` | This tool modifies `/etc/passwd` and updates user's login shell specified there.  On the majority of systems this functionality is not used.
gpasswd                   | shadow-utils | administer `/etc/group` and `/etc/gshadow` | `chmod 0700` | This tool modifies `/etc/group` and `/etc/gshadow` files to allow nominated group administrators manage groups.  On the majority of systems this functionality is not used.
mount                     | util-linux   | mount a filesystem | `chmod 0700` | This helper binary allows to mount a filesystem in a specified location.  This is a privileged operation and should not be accessible to non-privileged users.  The only reason it was given the escalated privileges is to accommodate for the desktop users, so it would be convenient for them to work with removable media.
mount.nfs                 | nfs-utils    | mount an NFS filesystem | `chmod 0700` | This helper binary allows to mount an NFS filesystem in a specified location.  This is a privileged operation and should not be accessible to non-privileged users.  The only reason it was given the escalated privileges is to accommodate for the desktop users, so it would be convenient for them to work with GUI tools representing network resources.
newgrp      | shadow-utils | log in to a new group | `chmod 0700` | An equivalent for `su` but for changing the session group.  Most likely you never used this utility as the majority of users.
passwd                    | passwd       | changes user's password | `chmod 0700` | This tool works directly on the `/etc/shadow` file to change user's password.  In a modern world, if your server is accessible via SSH the best option would be to use key based authentication and do not use passwords at all.  However, sometimes password protected accounts are required, but in this case a system administrator is the only person who should make the call.
ping                      | ip-utils     | send ICMP ECHO_REQUEST to network hosts | `chmod 0711` and `setcap cap_net_raw+p` | In the most modern Linux distributions `ping` is not installed SUID as it was before, however, the majority of distributions set the `cap_net_admin` capability which is excessive.  The non-privileged users usually expect to be able to simply ping a destination host and not to play with extended parameters like setting TTL/QoS/etc.
ping6                     | ip-utils     | send ICMPv6 ECHO_REQUEST to network hosts | `chmod 0711` and `setcap cap_net_raw+p` | In the most modern Linux distributions `ping6` is not installed SUID as it was before, however, the majority of distributions set the `cap_net_admin` capability which is excessive.  The non-privileged users usually expect to be able to simply ping a destination host and not to play with extended parameters like setting TTL/QoS/etc.
screen                    | screen       | multiplexes a physical terminal between several processes | `chmod 0711` and setting SCREENDIR to `~/.screen` | From some point in time, at least RedHat started to use `/var/run/screen` for screen's socket files.  This opens an opportunity to hijack other users' sessions.  If you do not expect to share screen sessions with other users keeping the sockets inside your home directory is the best choice.
ssh-agent                 | openssh-clients | | `chmod 0711` |
su                        | util-linux      | | `chmod 0700` |
sudo                      | sudo            | | `chmod 0700` |
sudoedit                  | sudo            | | `chmod 0700` |
umount                    |
wall                      |
write                     |
dbus-daemon-launch-helper |
ssh-keysign               |
arping                    |
clockdiff                 |
netreport                 |
pam_timestamp_check       |
postdrop                  |
postqueue                 |
unix_chkpwd               |
usernetctl                |