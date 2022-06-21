This command can be used to pack all the needed py files in a tar.gz file, that will be used to create the JOB:
```
ls *.py |tar -czvf drift.tar.gz -T -
```
When we create the JOB we need to specify the following custom environment variables:

```
CONDA_ENV_TYPE -> service
```