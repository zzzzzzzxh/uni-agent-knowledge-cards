# How do we make OpenClaw native exec use the task Conda interpreter?

## When this applies

Use this when integrating OpenClaw 2026.9.2 with a task whose Python dependencies live in a Conda environment, especially when native `exec` still appears to use the system Python.

## What the evidence shows

The initial suspicion was that installing dependencies with system Python explained the failure, but the recalled successful runs had used the same host Conda environment and the successful run had also installed dependencies with system Python. That history did not establish which interpreter the native tool process selected. [Original interpreter question](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#why-the-tool-was-installing-packages-with-system-python) · [Earlier successful run](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#checking-the-earlier-successful-run)

The existing Mini-SWE-Agent integration keeps an optional `agent.conda_env_path`. For SWE tasks, the YAML selects the testbed, and OpenClaw configuration generation turns that selection into the native tool setting `tools.exec.pathPrepend`. [Request to compare Mini-SWE-Agent](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#request-to-check-the-existing-integration) · [Task environment selection](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#how-the-task-selects-the-native-tool-environment)

Two native `exec` probes separate the outcomes. The default process reported `sys.executable=/usr/bin/python3`, Python 3.10.12, and `sys.prefix=/usr`. The configured process reported `/opt/miniconda3/envs/testbed/bin/python3`, Python 3.9.20, the testbed prefix, and successful imports of `numpy`, `erfa`, and `astropy`. Both processes had empty `CONDA_PREFIX` and `CONDA_DEFAULT_ENV`, so those environment variables were not reliable evidence of interpreter selection in this case. [Results of both native exec probes](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#python-reported-by-the-two-native-exec-probes)

## What to do next

Set the task's `agent.conda_env_path` and ensure OpenClaw's generated configuration prepends that environment's executable directory through `tools.exec.pathPrepend`. Then run the check through the same native `exec` path the agent will use:

1. Record `sys.executable`, the Python version, and `sys.prefix`.
2. Import the task's decisive dependencies.
3. If the executable and prefix point to the task environment and imports succeed, proceed with the task run even if the two Conda environment variables are empty.
4. If they still point to `/usr` or imports fail, inspect the generated `tools.exec.pathPrepend` and the task-to-testbed selection before reinstalling packages.

## Limits and sources

This evidence covers OpenClaw 2026.9.2 and two native `exec` samples described in a transcribed record; it does not include the generated configuration or raw probe output. A later GPU Astropy check recorded one scored session at 1.0 and one finished 42-turn trajectory, but the record does not directly tie that result to a captured interpreter probe, so it is historical follow-up rather than proof that interpreter selection caused the score. [Interpreter probes](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#python-reported-by-the-two-native-exec-probes) · [Single-task acceptance result](../../sources/2026-10-09-openclaw-native-exec-python-selection.md#scored-astropy-run)
