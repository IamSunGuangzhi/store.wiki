
## How to build OpenPAI system

### Index
- [Step 1. Prepare Deployment Environment](#c-step-1)
- [Step 2. Prepare Configuration](#c-step-2)
- [Step 3. Deploy Kubernetes](#c-step-3)
- [Step 4. Update cluster configuration into Kubernetes](#c-step-4)
- [Step 5. Start all OpenPAI services](#c-step-5)

***

### Step 1. Prepare Deployment Environment <a name="c-step-1"></a>
```bash

# Pull the dev-box image from Docker Hub
sudo docker pull docker.io/openpai/dev-box:v0.14.0

# Run your dev-box
# Assume the path of custom-hadoop-binary-path in your service-configuration is /pathHadoop,
#   and the path of your cluster-configuration is /pathConfiguration.
# By now, you can leave it as it is, we only mount those two directories into docker container for later usage.
sudo docker run -itd \
        -e COLUMNS=$COLUMNS -e LINES=$LINES -e TERM=$TERM \
        -v /var/run/docker.sock:/var/run/docker.sock \
        -v /pathConfiguration:/cluster-configuration  \
        -v /hadoop-binary:/hadoop-binary  \
        --pid=host \
        --privileged=true \
        --net=host \
        --name=dev-box \
        docker.io/openpai/dev-box:v0.14.0

# Working in your dev-box
sudo docker exec -it dev-box /bin/bash
cd /pai

# Now you are free to configure your cluster and run PAI commands...

```

***

### Step 2. Prepare Configuration <a name="c-step-2"></a>
Firstly, install the nvidia driver.
```bash
#!/bin/bash

NVIDIA_VERSION=410.73
DRIVER_PATH=/var/drivers/nvidia
CURRENT_DRIVER=${DRIVER_PATH}/current
NV_DRIVER=$DRIVER_PATH/$NVIDIA_VERSION
NV_DRIVER_FLODER=NVIDIA-Linux-x86_64-$NVIDIA_VERSION
NV_DRIVER_RUN_FILE=NVIDIA-Linux-x86_64-$NVIDIA_VERSION.run


echo $NV_DRIVER/lib > /etc/ld.so.conf.d/nvidia-drivers.conf
echo $NV_DRIVER/lib64 >> /etc/ld.so.conf.d/nvidia-drivers.conf


if [ ! -d "$NV_DRIVER_FLODER" ] ; then
  if [ ! -f "$NV_DRIVER_RUN_FILE" ] ; then
    wget --no-verbose http://us.download.nvidia.com/XFree86/Linux-x86_64/$NVIDIA_VERSION/NVIDIA-Linux-x86_64-$NVIDIA_VERSION.run
  fi
  chmod 750 ./NVIDIA-Linux-x86_64-$NVIDIA_VERSION.run
  bash ./NVIDIA-Linux-x86_64-$NVIDIA_VERSION.run --extract-only
fi


./NVIDIA-Linux-x86_64-$NVIDIA_VERSION/nvidia-installer \
    --utility-prefix=$NV_DRIVER \
    --opengl-prefix=$NV_DRIVER \
    --x-prefix=$NV_DRIVER \
    --compat32-prefix=$NV_DRIVER \
    --opengl-libdir=lib64 \
    --utility-libdir=lib64 \
    --x-library-path=lib64 \
    --compat32-libdir=lib \
    --dkms \
    -a -s -N

modprobe nvidia-uvm

cp -r $NV_DRIVER/lib/* $NV_DRIVER/lib64/* /usr/lib/x86_64-linux-gnu/
cp -r $NV_DRIVER/bin/* /usr/bin/
```   
Then, generate the cluster configuration.
#### No.1 Write Quick start <a name="Generate"></a>
An example yaml file is shown below. Note that you should change the IP address of the machine and ssh information accordingly.

```YAML
# quick-start.yaml

# (Required) Please fill in the IP address of the server you would like to deploy OpenPAI
machines:
  - 192.168.1.11
  - 192.168.1.12

# (Required) Log-in info of all machines. System administrator should guarantee
# that the username/password pair or username/key-filename is valid and has sudo privilege.
ssh-username: pai
ssh-password: pai-password

# (Optional, default=None) the key file that ssh client uses, that has higher priority then password.
#ssh-keyfile-path: <keyfile-path>

# (Optional, default=22) Port number of ssh service on each machine.
#ssh-port: 22

# (Optional, default=DNS of the first machine) Cluster DNS.
#dns: <ip-of-dns>

# (Optional, default=10.254.0.0/16) IP range used by Kubernetes. Note that
# this IP range should NOT conflict with the current network.
#service-cluster-ip-range: <ip-range-for-k8s>
```

#### No.2 Generate OpenPAI configuration files <a name="Generate"></a>

##### (1) generate configuration files

```bash
cd /pai

# cmd should be executed under pai directory in the dev-box.

python paictl.py config generate -i /the/path/of/quick-start.yaml -o ~/pai-config -f
```

##### (2) update docker tag to release version

```bash
vi ~/pai-config/services-configuration.yaml
```
For example: v0.x.y branch, user should change docker-tag to v0.x.y.
```bash
docker-tag: v0.x.y
```

##### (3) changing gpu count and type

Quick start will generate node with 1 gpu with type generic, this may not suit your situation, for example, if you have two types of machines, and one type has 4 Tesla K80 gpu cards, and another has 2 Tesla P100 cards, you should modify your ~/pai-config/layout.yaml as following:

```YAML
machine-sku:
  GENERIC:
    mem: 64
    gpu:
      type: generic
      count: 4
    cpu:
      vcore: 16
    os: ubuntu16.04
  MASTER:
    mem: 64
    cpu:
      vcore: 16
    os: ubuntu16.04

machine-list:
  - dashboard: "true"
    docker-data: "/var/lib/docker"
    etcdid: "etcdid1"
    hostip: "192.168.1.11"
    hostname: "$hostname"
    k8s-role: "master"
    machine-type: "MASTER"
    nodename: "192.168.1.11"
    pai-master: "true"
    password: "$passwd"
    ssh-port: "22"
    username: "$username"
    zkid: "1"
    
  - docker-data: "/var/lib/docker"
    hostip: "192.168.1.12"
    hostname: "$hostname"
    k8s-role: "worker"
    machine-type: "GENERIC"
    nodename: "192.168.1.12"
    pai-worker: "true"
    password: "$passwd!"
    ssh-port: "22" 
    username: "$username"
```


***

### Step 3. Deploy Kubernetes <a name="c-step-3"></a>
#### Command

```bash
cd pai

python paictl.py cluster k8s-bootup -p ~/pai-config
```

The `paictl` tool does the following things:

- Install `kubectl` command in the current machine (or the dev-box).

- Generate Kubernetes-related configuration files based on `layout.yaml`, `kubernetes-configuration.yaml` and `k8s-role-definition.yaml`.

- Use `kubectl` to boot up Kubernetes on target machines.


#### How to check <a name="ref_check"></a>

After this step, the system maintainer can check the status of Kubernetes by accessing Kubernetes Dashboard:

```
http://<master-ip>:9090
```

Where `<master-ip>` denotes the IP address of the load balancer of Kubernetes master nodes. When there is only one master node and a load balancer is not used, it is usually the IP address of the master node itself.

***

### Step 4. Update cluster configuration into Kubernetes <a name="c-step-4"></a>

```bash
python paictl.py config push -p /path/to/config/dir
```

***

### Step 5. Start all OpenPAI services <a name="c-step-5"></a>
PAI services can then be deployed to it using `paictl` tool:

```bash
cd pai

# cmd should be executed under /pai directory in the environment.

python paictl.py service start
```

If the `-n` parameter is specified, only the given service, e.g. `rest-server`, `webportal`, `watchdog`, etc., will be deployed. If not, all PAI services will be deployed. In the latter case, the above command does the following things:

- Generate Kubernetes-related configuration files based on `layout.yaml`.

- Use `kubectl` to set up config maps and create pods on Kubernetes.

### How to check
After this step, the system maintainer can check the status of OpenPAI services by accessing OpenPAI kubernetes web portal:

```bash
http://<master-ip>:9090/#!/pod?namespace=default
```

