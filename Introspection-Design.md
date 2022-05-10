# Use cases
* Know which injection keys are being instantiated

* Track which asynchronous instantiations are in progress and what
  triggered them.

* Track any running setup tasks and which instantiation (if any)
  triggered them.

* Track any instantiations triggered by setup tasks

* Ask a SetupTaskMixin which setup tasks it would run and what their
  dependencies are.

# Examples of resulting UIs

* tree of enclave->machine->setup_tasks

* List of running instantiations->setup_tasks showing blockages

* Tree of injectors showing dependencies
