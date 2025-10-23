- Remote Libvirt Support (Spencer)
Move carthage.vm to carthage.libvirt, convert to plugin, and shim carthage.vm to still function
This directly supports construction of VMs on remote machines we do not want to load the carthage tooling on.
- Carthage plugin recursion is not ideal
  - Layouts that do not deploy to AWS still require dependencies for aws (boto3) due to plugin dependency recursion
Some plugins are updated/cloned twice or more
If L includes A, and A includes B
Then L includes C, which also includes B
Then B is updated/cloned twice not once.
Carthage core logging? Should everything inherit from a top-level logger?
Noting inconsistency where some things explicitly declare their own logger with logging.getLogger in their module. But we could `from carthage.logging import get_child` and construct a hierarchy of loggers from the main library.
Carthage / carthage-runner command relationships
Move the runner to a sub-command?
Run the layout with a single file
`carthage layout -c config.yml mylayout.py`
Minimize dependencies for `carthage install_dependencies` to install necessary deb dependencies? Installing pyproject.toml with pip makes apt upset and –break-packages is not ideal
