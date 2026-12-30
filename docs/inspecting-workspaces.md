# Inspect a Dagster workspace

Start with [workspace.yaml](../workspace.yaml). Identify the locations it references and compare them with the packages in [python_modules](../python_modules). The top-level README is a symbolic link into the Python package tree.

When adapting an [example](../examples), first identify its inputs, outputs and resources. Check any runtime assumptions in the [documentation](./) and [migration notes](../MIGRATION.md). Use the [integration tests](../integration_tests) to see how services are prepared before trying a run with local fixtures.
