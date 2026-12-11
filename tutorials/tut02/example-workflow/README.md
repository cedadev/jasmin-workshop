# Running the workflow

## To run the workflow

```bash
# validate the Cylc workflow configuration
cylc validate .

# install it into ~/cylc-run
cylc install .

# run the workflow
cylc play example-workflow
```

Or `cylc vip .` for short.

## To stop the workflow (if failed/still running)

<dl>
  <dt><code>cylc stop example-workflow</code></dt>
  <dd>Wait for submitted/running tasks to complete, then shutdown.</dd>
</dl>
<dl>
  <dt><code>cylc stop example-workflow --kill</code></dt>
  <dd>Kill submitted/running tasks, then shutdown.</dd>
</dl>
<dl>
  <dt><code>cylc stop example-workflow --now</code></dt>
  <dd>Leave submitted/running tasks running, then shutdown.</dd>
</dl>

## To clean out the workflow working directory

`cylc clean example-workflow`

## Working directory

When Cylc installs the workflow it creates a
[run directory](https://cylc.github.io/cylc-doc/stable/html/glossary.html#term-run-directory)
in `~/cylc-run` where files will be created when the workflow is run.

```
$HOME/cylc-run/<workflow_name>/runN/
```

### Working directory for the example workflow

In the case of the `example-workflow` the working directory will be:

```
$HOME/cylc-run/example-workflow/runN/
```

The example workflow uses this as the common location for all scripts and the outputs
directory to be located in. 

### Viewing the workflow graph of the workflow

To view the workflow graph of your workflow, run:

```
cylc graph .
```

### Viewing available platform options on the system

```
cylc config --platforms
```

This will list the options you have available that you can use in your `flow.cylc` file - such as running on the local system, or on lotus, e.g.:

```
$ cylc config --platforms
[platforms]
    [[localhost]]
        install target = localhost
        copyable environment variables = FCM_VERSION
        submission polling intervals = PT30M
        execution polling intervals = PT30M
        execution time limit polling intervals = PT5M, PT10M
        clean job submission environment = True
    [[lotus]]
        install target = localhost
        copyable environment variables = FCM_VERSION
        submission polling intervals = PT30M
        execution polling intervals = PT30M
        execution time limit polling intervals = PT5M, PT10M
        clean job submission environment = True
        hosts = localhost
        job runner = slurm
        [[[meta]]]
            description = LOTUS Slurm job
```
