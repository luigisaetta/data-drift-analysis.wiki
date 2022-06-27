The call to the function identify_data_drift() produce as result an array of objects, like this one:

```
[{'Column': 'Age',
  'Type': 'continuous',
  'p_value': 0.00034,
  'threshold': 0.01,
  'stats': '[37.81, 9.17, 19.0, 31.0, 36.0, 43.25, 61.0],[40.36, 9.01, 21.0, 34.0, 39.0, 46.75, 63.0]',
  'was_distance_norm': 0.067,
  'delta_mean_norm': 0.067},
 {'Column': 'MaritalStatus',
  'Type': 'categorical',
  'p_value': 0.0,
  'threshold': 0.01,
  'stats': '[[[267. 529. 380.]]\n\n [[ 60. 234.   0.]]]'},
 {'Column': 'MonthlyIncome',
  'Type': 'continuous',
  'p_value': 0.0,
  'threshold': 0.01,
  'stats': '[6433.62, 4614.91, 1009.0, 2931.25, 4965.5, 8097.0, 19973.0],[7780.19, 5061.9, 2359.0, 3888.75, 5815.0, 9862.0, 20999.0]',
  'was_distance_norm': 0.209,
  'delta_mean_norm': 0.209},
 {'Column': 'SalaryLevel',
  'Type': 'continuous',
  'p_value': 0.00025,
  'threshold': 0.01,
  'stats': '[3703.16, 1850.47, 466.0, 2154.0, 3710.0, 5328.0, 6874.0],[4386.51, 1852.48, 1332.0, 2780.0, 4241.0, 6062.0, 7660.0]',
  'was_distance_norm': 0.185,
  'delta_mean_norm': 0.185}]
```
For every column where it has identified signs of drift, it is reported:
* the column name
* the column type (categorical, ..)
* the value computed for the p_value
* the value used in the tests for the threshold

If the column is **numerical**, I have added some statistics:
* mean, dev. standard, min, perc, max; As computed by df.describe()
* The Wasserstein distance 
* the Difference between mean, normalized

