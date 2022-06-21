Since our Python code will be divided in more than one .py file, we need to create a tar.gz file containing all py files.

This command can be used to pack all the needed py files in a tar.gz file, that will be used to create the JOB:
```
ls *.py |tar -czvf drift.tar.gz -T -
```
The tar.gz file will be uploaded as Job artifact.

When we create the JOB, we need to specify the following custom environment variables:

```
CONDA_ENV_TYPE -> service
CONDA_ENV_SLUG -> <slug for the CONDA env (ex: generalml_p37_cpu_v1)
JOB_RUN_ENTRYPOINT -> <the name of py file to start the job run (ex: test_drift_analysis.py)>
```
In the repository you'll find two python files that can be used to create a complete working example:
* test_drift_analysis.py (the main)
* drift_analysis.py (with all the functions)

The example expect two csv files (ref, new dataset) in the bucket drift_input and produces a repost (csv) in drift_output.
You need to pack the two files in atar.gz (see above).

In the [Notebook](https://github.com/luigisaetta/data-drift-analysis/blob/main/launch_job_data_drift.ipynb) we show how to define, create and run a JOB (for Drift Analysis) from a Notebook, using ADS.