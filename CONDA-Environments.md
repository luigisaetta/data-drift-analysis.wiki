The code should work without many troubles in any conda environments.

I have tested it in the following environments:
* generalml_p37_cpu_v1
* custom env, cloned from generalml_p37_cpu_v1, where I have upgraded **ADS** to **2.5.10** with all_optional

As of now, the core doesn't depend on ADS. ADS library could be used, for example, to read dataset from Object Storage.

Upgrade to ADS 2.5.10
```
python3 -m pip install oracle-ads[all-optional]==2.5.10
```

**Workaround** needed:
If you upgrade ADS to 2.5.10 there is only one workaround needed: the upgrade of the library onnxconverter-common
```
pip install -U onnxconverter-common
```
