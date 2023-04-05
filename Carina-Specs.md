Specs for each node (CPUs and GPUs) in Carina:

### Partition: `gpu`

Nodes: secure-gpu-1, secure-gpu-2
* CPUs: 32
* GPUs: 2 P100s (16GB each)
* RAM: 370GB

Nodes: secure-gpu-3, secure-gpu-4, secure-gpu-5, secure-gpu-6, secure-gpu-7
* CPUs: 20
* GPUs: 4 V100s (32GB each)
* RAM: 250GB
* nvidia-smi:
<img width="797" alt="Screen Shot 2023-03-29 at 6 54 39 PM" src="https://user-images.githubusercontent.com/5491790/228707955-d13813bc-18be-48b8-8f6a-7324bb1886ef.png">


### Partition: `nigam-a100`

Nodes: secure-gpu-9
* CPUs: 56
* GPUs: 4 A100s (80GB each)
* RAM: 450GB
* nvidia-smi:
<img width="802" alt="Screen Shot 2023-03-29 at 6 54 07 PM" src="https://user-images.githubusercontent.com/5491790/228708069-6e60f2f7-6bdf-482c-8e1e-a5bf2e8c11e1.png">

### Partition: `normal`

Nodes: secure-1,secure-2,secure-6,secure-11,secure-15
* CPUs: 32
* RAM: 370GB

## Commands

To get specs for a specific node (i.e. machine), use:
```bash
scontrol show nodes secure-gpu-9
```

To get specs for a partition (i.e. a collection of nodes), use:
```bash
scontrol show partition nigam-a100
```