##### Show MIG mode status for each GPU

```
$ nvcnt gb-nvl-027-compute07 sh -c 'nvidia-smi --query-gpu=index,mig.mode.current --format=csv'
Executing on pod nvidia-mig-manager-zz5h8 (node: gb-nvl-027-compute07)...
Defaulted container "nvidia-mig-manager" out of: nvidia-mig-manager, toolkit-validation (init)
index, mig.mode.current
0, Enabled
1, Disabled
2, Disabled
3, Disabled
```

#### Disable MIG mode for all GPUs

```
$ nvcnt gb-nvl-027-compute07 sh -c 'nvidia-smi -i 0,1,2,3 -mig 0'
Executing on pod nvidia-mig-manager-8c9kz (node: gb-nvl-027-compute07)...
Defaulted container "nvidia-mig-manager" out of: nvidia-mig-manager, toolkit-validation (init)
Disabled MIG Mode for GPU 00000008:01:00.0
Disabled MIG Mode for GPU 00000009:01:00.0
Disabled MIG Mode for GPU 00000018:01:00.0
Disabled MIG Mode for GPU 00000019:01:00.0
All done.
```

##### List all MIG devices 

```
$ nvcnt gb-nvl-027-compute06 nvidia-smi mig -lgi
Executing on pod nvidia-mig-manager-rwvzj (node: gb-nvl-027-compute06)...
Defaulted container "nvidia-mig-manager" out of: nvidia-mig-manager, toolkit-validation (init)
+---------------------------------------------------------+
| GPU instances:                                          |
| GPU   Name               Profile  Instance   Placement  |
|                            ID       ID       Start:Size |
|=========================================================|
|   0  MIG 1g.24gb           19        7          0:1     |
+---------------------------------------------------------+
```

##### Destroy all MIG devices

```
$ nvcnt gb-nvl-027-compute06 sh -c 'nvidia-smi mig -dci && nvidia-smi mig -dgi'
Executing on pod nvidia-mig-manager-dg8ss (node: gb-nvl-027-compute06)...
Defaulted container "nvidia-mig-manager" out of: nvidia-mig-manager, toolkit-validation (init)
Successfully destroyed compute instance ID  0 from GPU  0 GPU instance ID 13
Successfully destroyed compute instance ID  0 from GPU  0 GPU instance ID  1
Successfully destroyed GPU instance ID 13 from GPU  0
Successfully destroyed GPU instance ID  1 from GPU  0
```

##### Get vBIOS version
```
$ nvcnt gb-nvl-027-compute06  nvidia-smi --query-gpu=vbios_version --format=csv
Executing on pod nvidia-mig-manager-dg8ss (node: gb-nvl-027-compute06)...
Defaulted container "nvidia-mig-manager" out of: nvidia-mig-manager, toolkit-validation (init)
vbios_version
97.00.B9.00.22
97.00.B9.00.22
97.00.B9.00.22
97.00.B9.00.22
```




### Helpers

#### `nvcnt`: run command in MIG manager pod (GPU Operator operand)

```bash
# Note(JP): run cmd in nvidia-mig-manager pod because that one has highest
# privileges. I use this for example to run `nvcnt gb-nvl-027-compute06
# nvidia-smi`
nvcnt() {
  if [ -z "$1" ]; then
    echo "Usage: nvcnt <node-name> [command...]"
    return 1
  fi
  local node="$1"
  shift  # Remove first argument, leaving remaining args in $@

  local pod
  pod=$(kubectl get pod -n gpu-operator -l app=nvidia-mig-manager \
    --field-selector spec.nodeName="$node" \
    --no-headers -o custom-columns=":metadata.name")

  if [ -z "$pod" ]; then
    echo "No pod found on node $node"
    return 1
  fi

  echo "Executing on pod $pod (node: $node)..."
  kubectl -n gpu-operator exec -it "$pod" -- "$@"
}
```


## `nvmm`, multi-node

Running on a single node, or on all nodes.

##### Inspect board part number:

```
± ./nvmm all sh -c "nvidia-smi -q | grep 'Board Part Number'"
run on all nodes in parallel ... 
done

NODE gb-nvl-027-compute06
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3

NODE gb-nvl-027-compute07
    Board Part Number                     : 699-2G548-0201-TS2
    Board Part Number                     : 699-2G548-0201-TS2
    Board Part Number                     : 699-2G548-0201-TS2
    Board Part Number                     : 699-2G548-0201-TS2

NODE gb-nvl-027-compute08
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3

NODE gb-nvl-027-compute09
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
    Board Part Number                     : 699-2G548-0201-TS3
```

The `699-2G548-0201-TS2` behaves differently (has an 8g MIG profile, and allows for four simultaneous 2g.47gb instances).

##### Memory utilization, temperature (reflects MIG usage)

```
watch -n2 './nvmm all nvidia-smi --query-gpu=memory.used,temperature.gpu --format=csv'
```

##### List processes, including on MIG devices

```
watch -n4 './nvmm all sh -c "nvidia-smi | grep -v "==" | grep -v -- "---" | grep -A10 Processes"'
```

##### Show MIG enabled 

```
watch -n5 './nvmm all nvidia-smi --query-gpu=index,mig.mode.current --format=csv' 
```

##### All MIG devices (per node, per GPU)

```
watch -n2 './nvmm all nvidia-smi -L'
```