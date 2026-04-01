# Robot Command Setup

## Installation

To enable the `robot` command globally, you need to add it to your shell configuration file (`~/.bashrc`).

Append the following function to your `~/.bashrc`:

```sh
# Automatically enable the robot command when entering a robotics project
robot() {
    if [ -f ".docker/scripts/robot" ]; then
        bash .docker/scripts/robot "$@"
    else
        echo "robot: not inside a robotics project"
    fi
}
````

Then reload your shell configuration:

```sh
source ~/.bashrc
```

## Usage

After this, you can invoke `robot` from any directory.

* If executed inside a valid robotics project (i.e., a directory containing `.docker/scripts/robot`), it will execute the corresponding script.
* Otherwise, it will return a warning message indicating that you are not inside a valid project.

## Notes

* This approach keeps the command globally available without polluting the system PATH.
* Behavior is context-aware and depends on the current working directory.