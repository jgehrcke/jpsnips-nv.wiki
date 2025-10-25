
##### Destroy all MIG devices

```
$ nvcnt gb-nvl-027-compute06 bash -c 'nvidia-smi mig -dci && nvidia-smi mig -dgi'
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