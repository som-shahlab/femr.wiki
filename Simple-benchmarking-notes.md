Time and memory to perform the following operation on the 1% extract:

```python
lengths = collections.defaultdict(int)
for patient in patients:
    num_nones = sum(event.value is not None for event in patient.events)
    lengths[num_nones] += 1
```

| Approach  | Time | Memory | Disk | 
| -------- | ------------- | --- | --- |
| C++ in memory | 0.46 seconds | 0.2 GB | 4.6 GB |
| Python in memory | 4.58 seconds | 26 GB | 5.5 GB | 
| Python in C++ database | 136 seconds | 3.9 GB |  4.6 GB| 
| Python in pickle database  | 69 seconds | 5.8 GB | 5.5 GB | 