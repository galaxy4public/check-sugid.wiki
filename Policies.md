This page accumulates the knowledge and provides the rationale behind the restrictions implemented in the sample policy files.

Binary name | Package | Description | Proposed restriction | Rationale
:---------- | :------ | :---------- | :------------------- | :--------
chage       | shadow-utils | change user password expiry information | `chmod 0700 chage` | The relaxed permission were originally given to the binary so users would be able to check when their password is going to be expired. On the majority of the systems, though, this functionality is not used.