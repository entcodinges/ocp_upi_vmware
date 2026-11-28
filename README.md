# OpenShift on VMware vSphere – Agent-based Installer (disconnected, static IPs)

## Files

The repo holds two alternative ways to describe the same cluster. Use **one** of them, never both in the same install directory.

**Option A – install-config flow** (repo root):

| File | Purpose |
|------|---------|
| `install-config.yaml` | Cluster definition, vSphere platform, VIPs, mirror registry |
| `agent-config.yaml` | Rendezvous IP, NTP, hosts with MAC addresses and static nmstate config |

**Option B – ZTP-manifest flow** (`install-dir/`, laid out as the installer expects):

```
install-dir/
├── cluster-manifests/
│   ├── agent-cluster-install.yaml   # topology, networking, VIPs, platformType VSphere
│   ├── cluster-deployment.yaml      # cluster name, base domain, pull secret ref
│   ├── cluster-image-set.yaml       # release image in the mirror registry
│   ├── infraenv.yaml                # agent ISO settings, NTP, NMStateConfig selector
│   ├── nmstateconfig.yaml           # static IPs per host (matched by MAC)
│   └── pull-secret.yaml             # mirror registry credentials
└── mirror/
    ├── registries.conf              # mirror mappings (replaces imageDigestSources)
    └── ca-bundle.crt                # CA of the mirror registry
```

Differences from option A:
- There is no `agent-config.yaml`. The **first** NMStateConfig (master-0) becomes the rendezvous host, and NTP is set in `infraenv.yaml`.
- Hostnames come from the **reverse DNS (PTR) records**, and roles are assigned automatically: the first 3 hosts become control-plane nodes.
- vCenter credentials and failure domains go into the `agent-install.openshift.io/install-config-overrides` annotation of `agent-cluster-install.yaml`, as JSON with the same structure as `platform.vsphere` in `install-config.yaml`. The JSON must stay valid; the header of that file has a one-line check.
- To see the exact format your installer version expects, fill in option A and run `openshift-install agent create cluster-manifests --dir <copy>`, then compare the generated files with `install-dir/`.

## Placeholders

Every value you need to change is marked `CHANGEME_*`. List all of them with:

```bash
grep -rhoE 'CHANGEME_[A-Z0-9_]*' *.yaml install-dir | sort -u
```

| Placeholder | Meaning |
|-------------|---------|
| `CHANGEME_CLUSTER_NAME`, `CHANGEME_BASE_DOMAIN` | Cluster name and base domain (`api.<cluster>.<domain>`) |
| `CHANGEME_MACHINE_NETWORK_CIDR`, `CHANGEME_PREFIX_LENGTH` | Node network, e.g. `192.168.100.0/24` and `24` |
| `CHANGEME_GATEWAY_IP`, `CHANGEME_DNS_SERVER`, `CHANGEME_NTP_SERVER` | Default gateway, DNS and NTP server |
| `CHANGEME_API_VIP`, `CHANGEME_INGRESS_VIP` | VIPs for `api`/`api-int` and `*.apps` |
| `CHANGEME_<NODE>_HOSTNAME`, `_IP`, `_MAC` | FQDN, static IP and VM MAC address of each node (`MASTER0` is the rendezvous host) |
| `CHANGEME_VCENTER_*`, `CHANGEME_DATACENTER`, `CHANGEME_COMPUTE_CLUSTER`, `CHANGEME_DATASTORE`, `CHANGEME_PORTGROUP` | vSphere details |
| `CHANGEME_MIRROR_REGISTRY`, `CHANGEME_MIRROR_REGISTRY_CA`, `CHANGEME_BASE64_USER_PASS`, `CHANGEME_EMAIL` | Mirror registry (`host:port`), its CA, credentials |
| `CHANGEME_SSH_PUBLIC_KEY` | SSH public key for user `core` |
| `CHANGEME_OCP_VERSION` | OpenShift release, e.g. `4.18.10` (option B, `cluster-image-set.yaml`) |

Use the same value everywhere a placeholder appears, for example with `grep -rl CHANGEME_MASTER0_IP . | xargs sed -i 's/CHANGEME_MASTER0_IP/192.168.100.11/g'`.

## Prerequisites

1. **DNS** (forward and reverse records for the nodes):
   - `api.<cluster>.<domain>` → `CHANGEME_API_VIP`
   - `api-int.<cluster>.<domain>` → `CHANGEME_API_VIP`
   - `*.apps.<cluster>.<domain>` → `CHANGEME_INGRESS_VIP`
   - Each node hostname → its IP (A and PTR records)
2. **NTP** reachable from all nodes.
3. **Mirror registry** containing the release and operator content, mirrored with `oc-mirror`.
   Copy the `imageDigestSources` from `idms-oc-mirror.yaml` into `install-config.yaml`.
4. **VMs** (minimum: 4 vCPU, 16 GB RAM, 120 GB disk for each node):
   - Guest OS: Red Hat Enterprise Linux 9 (64-bit), NIC type vmxnet3
   - Set a **manual MAC address** on each VM, matching `agent-config.yaml`
   - Set the advanced parameter `disk.EnableUUID = TRUE`
   - Put the VMs in the folder that `failureDomains[].topology.folder` names

## Load balancing (no external HAProxy needed)

With `platform: vsphere` and `apiVIPs` / `ingressVIPs` set in `install-config.yaml`, the cluster runs its own load balancing:

- **API VIP**: keepalived floats `CHANGEME_API_VIP` across the control-plane nodes, and HAProxy pods on those nodes balance traffic to the API servers on port 6443.
- **Ingress VIP**: keepalived floats `CHANGEME_INGRESS_VIP` across the nodes that run the router pods (normally the workers), for ports 80 and 443.
- **During installation**, the API VIP sits on the rendezvous host (master-0) until the control plane is up.

The VIPs still need some network setup:

- Both VIPs must be free IPs inside `machineNetwork`, in the same layer-2 segment (vSphere port group) as the nodes.
- DNS must resolve `api` and `api-int` to the API VIP, and `*.apps` to the Ingress VIP (see [Prerequisites](#prerequisites)).
- The network must allow a VIP's MAC address to move between VMs. A standard vSphere port group allows this by default.

You need an external load balancer only if:

- you switch to `platform: none`, or
- you set `loadBalancer: type: UserManaged` under `platform.vsphere`, for example because the VIPs have to live in a different subnet or a corporate load balancer is required.

In either case, point the API and Ingress VIPs, or DNS, at that load balancer.

## Create the cluster – step by step

Run everything on a bastion host in the disconnected network. The bastion needs access to the mirror registry and to vCenter.

### 0. Tools on the bastion

| Tool | Purpose |
|------|---------|
| `oc`, `oc-mirror` | Mirror images, extract the installer, manage the cluster |
| `nmstatectl` (`dnf install nmstate`) | **Required** by `openshift-install agent create image` to validate the static network config |
| `govc` (optional) | Create the VMs from the command line instead of the vSphere Client |

Copy the binaries into the disconnected network along with the mirror archive.

### 1. Mirror the OpenShift release (oc-mirror v2)

`imageset-config.yaml`:

```yaml
kind: ImageSetConfiguration
apiVersion: mirror.openshift.io/v2alpha1
mirror:
  platform:
    channels:
      - name: stable-4.18             # CHANGEME: your channel
        minVersion: CHANGEME_OCP_VERSION
        maxVersion: CHANGEME_OCP_VERSION
  # operators:                        # optional: mirror operator catalogs as well
  #   - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.18
  #     packages:
  #       - name: odf-operator
```

```bash
# Connected side: mirror to disk (needs the Red Hat pull secret in ~/.docker/config.json)
oc mirror -c imageset-config.yaml file:///data/mirror --v2

# Copy /data/mirror into the disconnected network, then push it to the mirror registry
# (credentials for CHANGEME_MIRROR_REGISTRY in ~/.docker/config.json)
oc mirror -c imageset-config.yaml --from file:///data/mirror \
  docker://CHANGEME_MIRROR_REGISTRY --v2
```

The output in `/data/mirror/working-dir/cluster-resources/` contains `idms-oc-mirror.yaml`. You need it for `imageDigestSources` (option A), `install-dir/mirror/registries.conf` (option B) and step 3.

### 2. Fill in the placeholders

```bash
# Example for one value; repeat for every placeholder
grep -rl CHANGEME_MASTER0_IP *.yaml install-dir | xargs sed -i 's/CHANGEME_MASTER0_IP/192.168.100.11/g'

# Must print nothing before you continue
grep -rnoE 'CHANGEME_[A-Z0-9_]*' *.yaml install-dir
```

### 3. Extract the installer from the mirrored release

```bash
# Pull secret with the mirror registry credentials as a JSON file
echo '{"auths":{"CHANGEME_MIRROR_REGISTRY":{"auth":"CHANGEME_BASE64_USER_PASS"}}}' > pull-secret.json

oc adm release extract \
  --registry-config=pull-secret.json \
  --idms-file=/data/mirror/working-dir/cluster-resources/idms-oc-mirror.yaml \
  --command=openshift-install --to=. \
  CHANGEME_MIRROR_REGISTRY/openshift/release-images:CHANGEME_OCP_VERSION-x86_64

./openshift-install version     # must show CHANGEME_OCP_VERSION and the mirrored release image
```

A binary extracted this way already points to the mirrored release. You don't need `OPENSHIFT_INSTALL_RELEASE_IMAGE_OVERRIDE`.

### 4. Prepare the working directory

The installer **deletes** its input files, so always work on a copy in `install/` (ignored by git).

```bash
rm -rf install

# Option A – install-config flow
mkdir install && cp install-config.yaml agent-config.yaml install/

# Option B – ZTP-manifest flow
cp -r install-dir install
```

Optional for option A: render the manifests first, to review what the installer generates:

```bash
./openshift-install agent create cluster-manifests --dir install --log-level=info
ls install/cluster-manifests install/mirror
```

### 5. Create the agent ISO

```bash
./openshift-install agent create image --dir install --log-level=info
# -> install/agent.x86_64.iso
# -> install/auth/kubeconfig and install/auth/kubeadmin-password (keep them safe)
```

### 6. Create the VMs and boot the ISO

You can do this in the vSphere Client: upload the ISO to a datastore, then create each VM with the settings listed under [Prerequisites](#prerequisites). Or use `govc`:

```bash
export GOVC_URL='https://CHANGEME_VCENTER_FQDN' \
       GOVC_USERNAME='CHANGEME_VCENTER_USER' \
       GOVC_PASSWORD='CHANGEME_VCENTER_PASSWORD' \
       GOVC_DATACENTER='CHANGEME_DATACENTER' \
       GOVC_INSECURE=1           # or set GOVC_TLS_CA_CERTS to the vCenter CA

DS=CHANGEME_DATASTORE
FOLDER=/CHANGEME_DATACENTER/vm/CHANGEME_CLUSTER_NAME
POOL=/CHANGEME_DATACENTER/host/CHANGEME_COMPUTE_CLUSTER/Resources
ISO=iso/agent-CHANGEME_CLUSTER_NAME.iso

# Upload the ISO and create the VM folder
govc datastore.upload -ds "$DS" install/agent.x86_64.iso "$ISO"
govc folder.create "$FOLDER"

# name:MAC:vCPU:RAM(MB) – MACs must match agent-config.yaml / nmstateconfig.yaml
for vm in master-0:CHANGEME_MASTER0_MAC:4:16384 \
          master-1:CHANGEME_MASTER1_MAC:4:16384 \
          master-2:CHANGEME_MASTER2_MAC:4:16384 \
          worker-0:CHANGEME_WORKER0_MAC:4:16384 \
          worker-1:CHANGEME_WORKER1_MAC:4:16384; do
  IFS=: read -r name m1 m2 m3 m4 m5 m6 cpu mem <<< "$vm"
  mac="$m1:$m2:$m3:$m4:$m5:$m6"
  govc vm.create -on=false -folder "$FOLDER" -pool "$POOL" -ds "$DS" \
    -g rhel9_64Guest -c "$cpu" -m "$mem" \
    -disk 120GB -disk.controller pvscsi \
    -net 'CHANGEME_PORTGROUP' -net.adapter vmxnet3 -net.address "$mac" \
    -iso "$ISO" -iso-datastore "$DS" \
    "$name"
  govc vm.change -vm "$FOLDER/$name" -e disk.EnableUUID=TRUE
  govc device.boot -vm "$FOLDER/$name" -order disk,cdrom
done

# Power on all VMs; the rendezvous host (master-0) first
for name in master-0 master-1 master-2 worker-0 worker-1; do
  govc vm.power -on "$FOLDER/$name"
done
```

The boot order is disk first, then CD-ROM. On first boot the disk is empty, so the VM boots the ISO; once RHCOS is installed, it boots from disk.

### 7. Monitor the installation

```bash
./openshift-install agent wait-for bootstrap-complete --dir install --log-level=info
./openshift-install agent wait-for install-complete   --dir install --log-level=info
```

Troubleshooting on the rendezvous host:

```bash
ssh core@CHANGEME_MASTER0_IP
sudo journalctl -u assisted-service -f      # installation orchestration
sudo journalctl -u agent -f                 # agent on this host
sudo agent-gather -O > agent-gather.tar.xz  # log bundle for support
```

Common causes of failures: DNS records missing or wrong (including PTR), no NTP, the mirror registry CA isn't trusted, or a MAC address doesn't match the config.

### 8. Log in

```bash
export KUBECONFIG=$PWD/install/auth/kubeconfig
oc get nodes
oc get clusterversion
oc get co                                    # all operators Available=True, Degraded=False
cat install/auth/kubeadmin-password          # console: https://console-openshift-console.apps.CHANGEME_CLUSTER_NAME.CHANGEME_BASE_DOMAIN
```

Copy `install/auth/` to a safe place. You need it to access the cluster if the OAuth login breaks.

### 9. Post-installation (disconnected)

```bash
# Disable the default (internet) catalog sources
oc patch OperatorHub cluster --type merge -p '{"spec":{"disableAllDefaultSources":true}}'

# Apply the CatalogSources, IDMS/ITMS and signatures generated by oc-mirror
oc apply -f /data/mirror/working-dir/cluster-resources/

# Eject the agent ISO from all VMs (optional with govc)
for name in master-0 master-1 master-2 worker-0 worker-1; do
  govc device.cdrom.eject -vm "$FOLDER/$name"
done
```

If you used placeholder vCenter credentials, update the `vsphere-creds` secret in `kube-system` and the vSphere configuration of the cluster afterwards. Without them the vSphere CSI driver does not work. Check with:

```bash
oc get co storage
oc get storageclass
```
