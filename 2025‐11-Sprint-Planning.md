- Remote Libvirt Support (Spencer)
  Move carthage.vm to carthage.libvirt, convert to plugin, and shim carthage.vm to still function
  This directly supports construction of VMs on remote machines we do not want to load the carthage tooling on.
  
  Rationale: Some hypervisors are less dependency-tolerant
- What should we do about CI testing for libvirt
  - Cannot run kvm-backed libvirt on github hosted runners locally 
  - Possibly working with paid gitlab runners may have large enough cloud instances to support nested kvm
  -Ssh from  github runner;  leverage secret to run Carthage; use carthage remote pytest plugin

- Carthage plugin recursion is not ideal
  - For instance: layouts that do not deploy to AWS still require carthage-aws and dependencies (namely boto3) due to plugin dependency recursion
    Should we consider lazy-loading dependencies?
    - Disadvantage of having undeclared dependencies is suprise import errors when you use code paths that want them
    - We don't actually need to be depending on AWS in the case where it is currently problematic Sam will open an issue.

  - Some plugins are updated/cloned twice or more
    -See #129
    Example:
    ```
    If L includes A, and A includes B
    Then L includes C, which also includes B
    Then B is updated/cloned twice not once.
    ```

- Carthage core logging? Should everything inherit from a top-level logger?
  - Noting inconsistency where some things explicitly declare their own logger with logging.getLogger in their module.
    But we could `from carthage.logging import get_child` and construct a hierarchy of loggers from the main library.
    
    This could give us control of logging output for the whole module
    - Do we get this for free just from namespacing our logger names? Someone should test.


- Carthage / carthage-runner command relationships
  - Move the runner to a sub-command?
    
    Rationale: It feels like the top-level command `carthage` could take on the duties of the runner, but also expose shortcuts
    ```
    carthage generate . # generates artifacts, loads the console
    carthage deploy . # invokes the deployment machinery, loads the console
    carthage --no-console deploy . # invokes the deployment machinery, without the console
    ```

  - Run the layout with a single file
    
    Rationale: It may be more enticing for someone to run a simple layout as a file rather than a directory structure
    
    Challenges: How would configuration work? Would someone add keys directly to the layout?
    ```
    carthage generate --config mylayout_config.yml layout.py`
    carthage <command-that-runs-the-layout> layout.py
    ```
    We can retain `.` as "this directory should be loaded as a plugin", which is currently how things work

- Minimize dependencies for `carthage install_dependencies` to install necessary deb dependencies
  Rationale: Installing pyproject.toml with pip and using --break-system-packages feels wrong

  - Create core dependencies shell script until we come up with something better.

## Carthage Runner vs Carthage

- For now leaving commands with their current functions
- Probably valuable to document the split in functionality
  - carthage manages projects, may not fully import plugins, has consistent interface independent of layout
  - carthage-runner extends functionality based on layout; requires layout dependencies be present

- Turn scripts into entry points for better support for venvs and windows
- But leave a stub behind in bin in the dev tree that will adjust sys.path and call the entry point so you can still call scripts from the dev tree and get the version in the dev tree

- Examine runner with eye to decrufting
  - Should generate be a command rather than a cli option
  - Normalize --start and --stop options vs start/stop commands
- Normalize machine specific stuff ws deployment stuff
