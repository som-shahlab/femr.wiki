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

### Partition: `nigam-a100`

Nodes: secure-gpu-9
* CPUs: 56
* GPUs: 4 A100s (80GB each)
* RAM: 450GB

## Commands

To get specs for a specific node (i.e. machine), use:
```bash
scontrol show nodes secure-gpu-9
```

To get specs for a partition (i.e. a collection of nodes), use:
```bash
scontrol show partition nigam-a100
```