
## How to build OpenPAI system

### Index
- [Step 1. Prepare Deployment Environment](#c-step-1)
- [Step 2. Prepare Configuration](#c-step-2)
- [Step 3. Deploy Kubernetes](#c-step-3)
- [Step 4. Update cluster configuration into Kubernetes](#c-step-4)
- [Step 5. Start all OpenPAI services](#c-step-5)
- [Appendix. Validate deployment](#appendix)

***

### Step 1. Prepare Deployment Environment <a name="c-step-1"></a>

- Option A. Start Dev-box contianer as the environment.
```bash

# Pull the dev-box image from Docker Hub
sudo docker pull docker.io/openpai/dev-box:v0.x.y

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
        docker.io/openpai/dev-box:v0.x.y

# Working in your dev-box
sudo docker exec -it dev-box /bin/bash
cd /pai

# Now you are free to configure your cluster and run PAI commands...

```

- Option B. Install necessary dependency software on your host.
```bash
apt-get -y update

apt-get -y install \
      nano \
      vim \
      joe \
      wget \
      curl \
      jq \
      gawk \
      psmisc \
      python \
      python-yaml \
      python-jinja2 \
      python-paramiko \
      python-urllib3 \
      python-tz \
      python-nose \
      python-prettytable \
      python-netifaces \
      python-dev \
      python-pip \
      python-mysqldb \
      openjdk-8-jre \
      openjdk-8-jdk \
      openssh-server \
      openssh-client \
      git \
      bash-completion \
      inotify-tools \
      rsync \
      realpath \
      net-tools

pip install python-etcd docker kubernetes GitPython

# replace version number to latest, like v0.9.5.
git clone -b v0.x.y https://github.com/Microsoft/pai.git
```

Note 1: If you wanna manage the cluster in a machine belonging to OpenPAI, please choose Option B. Otherwise, Option A is highly recommended.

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
- Option A. Generate the Cluster Configuration from template
#### No.1 Write Quick start <a name="Generate"></a>
An example yaml file is shown below. Note that you should change the IP address of the machine and ssh information accordingly.

```YAML
# quick-start.yaml

# (Required) Please fill in the IP address of the server you would like to deploy OpenPAI
machines:
  - 192.168.1.11
  - 192.168.1.12
  - 192.168.1.13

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

python paictl.py config generate -i /pai/deployment/quick-start/quick-start.yaml -o ~/pai-config -f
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
  k80-node:
    mem: 40G
    gpu:
      type: Tesla K80
      count: 4
    cpu:
      vcore: 24
    os: ubuntu16.04
  p100-node:
    mem: 20G
    gpu:
      type: Tesla P100
      count: 2
    cpu:
      vcore: 24
    os: ubuntu16.04

machine-list:
  - hostname: xxx
    hostip: yyy
    machine-type: k80-node
  - hostname: xxx
    hostip: yyy
    machine-type: p100-node
```

- [Option B. Write your own Cluster Configuration](https://github.com/microsoft/pai/blob/v0.13.0/docs/pai-management/doc/customized-configuration.md)

If this is the first time for you to deploy OpenPAI, Option A is highly recommended.

If you wanna customize the configuration, you could firstly follow the Option A to generate a rough cluster configuration. And then you can follow Option B to customize your configuration according to your requirements.

If you are very familiar with OpenPAI, you could directly write your configuration based on the Option B.

***

### Step 3. Deploy Kubernetes <a name="c-step-3"></a>
#### Command

```bash
cd pai

python paictl.py cluster k8s-bootup \
  -p ~/pai-config
```

The `paictl` tool does the following things:

- Install `kubectl` command in the current machine (or the dev-box).

- Generate Kubernetes-related configuration files based on `layout.yaml`, `kubernetes-configuration.yaml` and `k8s-role-definition.yaml`.

- Use `kubectl` to boot up Kubernetes on target machines.


#### How to check <a name="ref_check"></a>

After this step, the system maintainer can check the status of Kubernetes by accessing Kubernetes Dashboard:

```
http://<master>:9090
```

Where `<master>` denotes the IP address of the load balancer of Kubernetes master nodes. When there is only one master node and a load balancer is not used, it is usually the IP address of the master node itself.

***

### Step 4. Update cluster configuration into Kubernetes <a name="c-step-4"></a>
If your cluster configuration is managed and stored in a host path, you could choose the Option A to update the configuration into the cluster.

If your cluster configuration is managed and stored at a git repo, you could choose the Option B to sync the configuration directly from git repo to cluster.

#### ```Option A. From local disk``` <a name="local_disk"></a>
```bash
python paictl.py config push -p /path/to/config/dir [-c ~/.kube/config]
```


#### ```Option B. From an external git repo``` <a name="git_repo"></a>

- First please write an external storage configuration. 
```YAML
#################
#     Git       #
#################

type: git
url: url of git code
branch: branch_name
path: path_in_repo
```

Note: You should do it at the first time to update configuraiton from git repo to the cluster. If you have done this steps before, you could skip it.


- Then, update this external storage configuration into kubernetes cluster with the following command.

```bash
python paictl.py config external-config-update -e external-config-path [ -c ~/.kube/config ]
```

- At last, execute the update command following

```
python paictl.py config push [-c ~/.kube/config]
```


***

### Step 5. Start all OpenPAI services <a name="c-step-5"></a>
PAI services can then be deployed to it using `paictl` tool:

```bash
cd pai

# cmd should be executed under /pai directory in the environment.

python paictl.py service start \
  [ -c ~/.kube/config] \
  [ -n service-name ]
```

If the `-n` parameter is specified, only the given service, e.g. `rest-server`, `webportal`, `watchdog`, etc., will be deployed. If not, all PAI services will be deployed. In the latter case, the above command does the following things:

- Generate Kubernetes-related configuration files based on `layout.yaml`.

- Use `kubectl` to set up config maps and create pods on Kubernetes.

### How to check
After this step, the system maintainer can check the status of OpenPAI services by accessing OpenPAI kubernetes web portal:

```bash
http://<master>:9090/#!/pod?namespace=default
```


***

### Appendix. Validate deployment <a name="appendix"></a>

- [A Guide to validate deployment](https://github.com/microsoft/pai/blob/v0.13.0/docs/pai-management/doc/validate-deployment.md)

***
