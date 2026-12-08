# 2026-10-09 — OpenClaw native exec and task Python selection

Paraphrased conversation and selected fields from the probes run on 9 October 2026. All times are UTC.

## Why the tool was installing packages with system Python

**06:32 · User.** Why does the tool keep installing dependencies with the system Python 3.10? Which environment did the previous successful run use, and can we test again in that environment?

## Checking the earlier successful run

**06:36 · Assistant.** After checking the earlier successful trajectory, the assistant reported that both runs used the same host Conda environment. The successful run had also used system Python to install dependencies.

## Request to check the existing integration

**07:21 · User.** Please check how the existing Mini-SWE-Agent integration handles this.

## How the task selects the native tool environment

**07:24 · Assistant.** The integration follows Mini-SWE-Agent's use of the optional `agent.conda_env_path` field. The SWE task YAML selects the testbed environment, and OpenClaw derives the native tool's `tools.exec.pathPrepend` setting from that configuration.

## Python reported by the two native exec probes

**Two native exec probes · OpenClaw 2026.9.2.** The default probe reported `sys.executable=/usr/bin/python3`, Python 3.10.12 and `sys.prefix=/usr`. The configured probe reported `/opt/miniconda3/envs/testbed/bin/python3`, Python 3.9.20 and the testbed prefix. It successfully imported `numpy`, `erfa` and `astropy`. Neither tool subprocess reported a value for `CONDA_PREFIX` or `CONDA_DEFAULT_ENV`.

## Scored Astropy run

**08:09 · Assistant and acceptance record.** A subsequent GPU run checked a single Astropy task. The acceptance record shows one scored session with a score of 1.0 and one finished trajectory with 42 turns.

The [public integration discussion](https://github.com/verl-project/uni-agent/pull/174#discussion_r4246229631) explains why this recipe configures the native execution path.
