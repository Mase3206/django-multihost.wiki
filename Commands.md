# Commands

Running `make install` creates a few symlinks to make running `deploy` and `create-group` much easier.

- `deploy`: A symlink residing at '/usr/local/bin/deploy' pointing to '/django/source/deploy.py'
    - can be executed by both the class admin(s) and group members
- `create-group`: A symlink residing at '/usr/local/bin/create-group' pointing to '/django/source/create-group.sh'
    - can only be executed by the class admin(s)