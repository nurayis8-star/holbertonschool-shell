# Permissions

- `0-iam_betty`: switches the current user to `betty`.

- `1-who_am_i`: prints the effective username of the current user.

- `2-groups`: prints all the groups the current user is part of .

- `3-new_owner`: changes the owner of the `hello` file to `betty`.

- `4-empty`: creates an empty file called `hello`.

- `5-execute`: adds execute permission to the owner of the `hello` file.

- `6-multiple_permissions`: adds execute permission to owner and group, and read permission to others on`hello`.

- `7-everybody`: adds execute permission to owner, group, and others on `hello`.

- `8-James_Bond`: sets permissions on `hello` to `007` (`-------rwx`).

- `9-John_Doe`: sets mode of `hello` to `753` (`-rwxr-x-wx`).

- `10-mirror_permissions`: copies the permission mode of `olleh` to `hello`.

- `11-directories_permissions`: adds execute permission to subdirectories without modifying regular files.

- `12-directory_permissions`: creates a `my_dir` directory with `751` permissions in the working directory.

- `13-change_group`: changes the group owner of `hello` to `school`.

- `14-change_owner_and_group`: changes owner to `vincent` and group owner to `staff` for files and directories in the working directory.

- `15-symbolic_link_permissions`: changes owner to `vincent` and group owner to `staff` for the symbolic link `_hello`.

- `16-if_only`: changes owner of `hello` to `vincent` only if currently owned by `guillaume`.
