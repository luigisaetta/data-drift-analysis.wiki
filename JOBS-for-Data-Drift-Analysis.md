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