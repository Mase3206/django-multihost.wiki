Running `make install` creates a few symlinks to make running `deploy` and `create-group` much easier.

- `deploy`: A symlink residing at '/usr/local/bin/deploy' pointing to '/django/source/deploy.py'
    - can be executed by both the class admin(s) and group members
- `create-group`: A symlink residing at '/usr/local/bin/create-group' pointing to '/django/source/create-group.sh'
    - can only be executed by the class admin(s)


## `deploy` Subcommands

Subcommands that deal with a specific stack will automatically detect which stack files are in the current directory, only allowing stacks to be selected.

- start: Starts the specified stack.
- stop: Stops the specified stack.
- status: Displays the current status of the specified stack.
- build: Build the Docker image(s) used in the stack.
- exec: Runs the specified command in the given stack and container.
- manage: Run manage.py with the specified arguments.
- prep: Prepare your group's folder for deployment.
- log: Display log output of the stack or one of its services.


## `create-group` usage

`create-group` is a super simple helper script to create a group's folder and link the necessary files from /django/source to their folder. 

```bash
create-group [term] [group]
# ex:
create-group fall24 group1
```

> [!NOTE]
> `create-group` does not create the term's folder. This needs to be manually created inside the '/django' folder. This is to prevent accidental duplicate terms from being created.
> ```bash
> mkdir /django/[term]
> # ex:
> mkdir /django/fall24
> ```