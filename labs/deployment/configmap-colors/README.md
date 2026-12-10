# Build a ConfigMap from Literals and Files

Use your local Minikube cluster. Run `kubectl config current-context` to confirm that `kubectl` points to your practice cluster. Start in the repository root.

## Prepare the input files

Run these commands in the same shell. The input files go in a temporary directory.

```bash
colors_dir="$(mktemp -d)"
mkdir "$colors_dir/primary"
printf 'c\n' > "$colors_dir/primary/cyan"
printf 'm\n' > "$colors_dir/primary/magenta"
printf 'y\n' > "$colors_dir/primary/yellow"
printf 'k\nknown as key\n' > "$colors_dir/primary/black"
printf 'blue\n' > "$colors_dir/favorite"
```

## Create and inspect the ConfigMap

```bash
kubectl create namespace ckad-colors
kubectl -n ckad-colors create configmap colors \
  --from-literal=text=black \
  --from-file="$colors_dir/favorite" \
  --from-file="$colors_dir/primary"

kubectl -n ckad-colors get configmap colors
kubectl -n ckad-colors get configmap colors -o yaml
```

Expect six entries under `data`. The literal creates the key `text`. The single file creates `favorite`. The directory contributes one key per file: `cyan`, `magenta`, `yellow`, and `black`. The value of each file-backed key is the file's content. The YAML output may show a `|` block for the multiline `black` value.

Print just that key and check that it contains both lines:

```bash
kubectl -n ckad-colors get configmap colors -o jsonpath='{.data.black}'
```

## Use ConfigMaps to configure containers

Apply [color-reader.yaml](color-reader.yaml) in the same namespace as the ConfigMap. It reads `colors.text` into `TEXT_COLOR` and mounts the `favorite` and `black` keys as files under `/etc/colors`.

```bash
kubectl -n ckad-colors apply -f labs/deployment/configmap-colors/color-reader.yaml
kubectl -n ckad-colors wait --for=condition=Ready pod/color-reader --timeout=90s
kubectl -n ckad-colors logs pod/color-reader
kubectl -n ckad-colors exec color-reader -- cat /etc/colors/black
```

The logs should show `Text color: black` and `Favorite color: blue`. The last command prints the two lines from the original `primary/black` file.

## Clean up

Delete the namespace created for this exercise with `kubectl delete namespace ckad-colors`. The local input files are under the temporary path stored in `colors_dir`.
