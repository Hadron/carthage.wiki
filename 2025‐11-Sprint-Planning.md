- Remote Libvirt Support (Spencer)
  Move carthage.vm to carthage.libvirt, convert to plugin, and shim carthage.vm to still function
  This directly supports construction of VMs on remote machines we do not want to load the carthage tooling on.
  
  Rationale: Some hypervisors are less dependency-tolerant

- Carthage plugin recursion is not ideal
  - For instance: layouts that do not deploy to AWS still require carthage-aws and dependencies (namely boto3) due to plugin dependency recursion
    Should we consider lazy-loading dependencies?

  - Some plugins are updated/cloned twice or more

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