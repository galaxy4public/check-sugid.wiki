This page accumulates the knowledge and provides the rationale behind the restrictions implemented in the sample policy files.

Binary name | Package      | Description | Proposed&nbsp;restriction | Rationale
:---------- | :----------- | :---------- | :------------------- | :--------
chage       | shadow-utils | change user password expiry information | `chmod 0700` | The relaxed permission were originally given to the binary so users would be able to check when their password is going to be expired. On the majority of the systems, though, this functionality is not used.
chfn        | util-linux   | change user's finger information | `chmod 0700` | This tool modifies `/etc/passwd` and updates user's information there.  On the majority of systems this functionality is not used.
chsh        | util-linux   | change user's login shell | `chmod 0700` | This tool modifies `/etc/passwd` and updates user's login shell specified there.  On the majority of systems this functionality is not used.
gpasswd     | shadow-utils | administer `/etc/group` and `/etc/gshadow` | `chmod 0700` | This tool modifies `/etc/group` and `/etc/gshadow` files to allow nominated group administrators manage groups.  On the majority of systems this functionality is not used.
