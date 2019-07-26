
## How to use OpenPAI system

### Index
- [Step 1. login OpenPAI](#c-step-1)
- [Step 2. submit jobs](#c-step-2)
- [Step 3. view job`s information](#c-step-3)


***

### Step 1. Login the OpenPAI system. <a name="c-step-1"></a>
##### (1) Access the [shannon OpenPAI](http://pai.shannonai.com)
##### (2) Click `Sigin in`
##### (3) Input the username and password
```bash
Note:the username is the name of LDAP. And the password is `username2018!`
```

***

### Step 2. Submit jobs. <a name="c-step-2"></a>
##### (1) Click `Submit job`
##### (2) Input the parameter:
- **jobName** is the name of current job. It must be unique in each user account. A meaningful name helps managing jobs well.

- **virtualCluster** Without modification.  

***

- **taskRoles** defines different roles in a job.

  For single server jobs, there is only one role in taskRoles.

  For distributed jobs, there may be multiple roles in taskRoles. For example, when TensorFlow is used to running distributed job, it has two roles, including parameter server and worker.

- **task role name** is the name of task role and it's used in environment variables in distributed jobs.

- **Command** is the command to run in this task role. It can be multiple commands. 

- **instanes** is number of instances of this task role. In single server jobs, it should be 1. In distributed jobs, it depends on how many instances are needed for a task role. For example, if it's 8 in a worker role of TensorFlow. It means there should be 8 Docker containers for the worker role.

- **Resources per instance/GPU count**, **Resources per instance/CPU vcore count**, **Resources per instance/Memory (MB)** are easy to understand. They specify corresponding hardware resources including the number of number of GPU, CPU core, and MB of memory.

- **Docker image** is the name of your own images. The default image is harbor.shannonai.com/shannon-train/train:v0.0.2.
```bash
desc: harbor.shannonai.com/shannon-train/train
image: harbor.shannonai.com/shannon-train/train:v0.0.2
```   
libname | version
 :-: | :-:
cuda | 10.0
cudnn | 7.6.0
go | 1.6.2
python | 3.6.6
numpy | 1.14.3  
scipy | 1.1.0
Tensorflow | 1.10.0
Keras | 2.1.6
PyTorch | 0.4.1
sklearn | 0.20.0
pandas | 0.23.4
lightgbm | 2.2.2
NNI | 0.9
hadoop | 2.7.2
hdfs-mount | latest
spark | 2.4.0
jupyter core | 4.5.0
jupyter-notebook | 6.0.0
qtconsole | 4.5.1
ipython | 7.6.1
ipykernel | 5.1.1
jupyter client | 5.3.1
nbconvert | 5.5.0
ipywidgets | 7.5.0
nbformat | 4.4.0
traitlets | 4.3.2

```bash
desc: tensorflow+python3.6 with gpu, cuda 9.0 
image: ufoym/deepo:tensorflow-py36-cu90
```   
libname | version
 :-: | :-:
cuda | 9.0
Tensorflow | latest 
python | 3.6


```bash
desc: tensorflow+python3.6 with cpu 
image: ufoym/deepo:tensorflow-py36-cpu
```   
libname | version
 :-: | :-:
Tensorflow | latest 
python | 3.6

```bash
desc: tensorflow+python2.7 with gpu, cuda 9.0 
image: ufoym/deepo:tensorflow-py27-cu90
```   
libname | version
 :-: | :-:
cuda | 9.0
Tensorflow | latest 
python | 2.7


```bash
desc: tensorflow+python2.7 with cpu 
image: ufoym/deepo:tensorflow-py27-cpu
```   
libname | version
 :-: | :-:
Tensorflow | latest 
python | 2.7


```bash
desc: pytorch+python3.6 with gpu, cuda 9.0 
image: ufoym/deepo:pytorch-py36-cu90
```   
libname | version
 :-: | :-:
cuda | 9.0
Pytorch | latest 
python | 3.6


```bash
desc: pytorch+python3.6 with cpu 
image: ufoym/deepo:pytorch-py36-cpu
```   
libname | version
 :-: | :-:
Pytorch | latest 
python | 3.6



Note: If you want use your own image, you should click `Custom`. Then you should input the docker image\`s url and `Auth`.

***

- **Parameters** is the parameters of Command. You could reference your parameters in command by <% $parameters.paramKey %>.

- **Secrets** is a special type of parameter which will be masked after submission. You could reference these secrets in command by <% $secrets.secretKey %>.

- **PAI environment variables** is the environment variables of PAI. You could reference these PAI Environment Variables in command by $envKey.

- **Data** is configured here will be mounted or copied into job container. You could use them with Container Path value below. You can choose these ways that include `From nfs`, `From local (<1G)`, `From http/https source `, `From github public repo`, `From PAI HDFS` to mount folder by click `Add data source `. When you choose `From nfs`, `From http/https source `, `From github public repo` and `From PAI HDFS`, you should input the Container path and nfs address(ex:172.22.22.64:/data/nfs/your-username), http/https address, repo address, hdfs address(hdfs://172.22.22.64:9000/). When you choose `From local (<1G)`, you should input the Container path and `Upload Files/Folder` by choosing the file or folder.
```bash
For example(NFS):
  No1. You should mkdir /data/nfs/your-username/code, /data/nfs/your-username/data, 
       /data/nfs/your-username/log and /data/nfs/your-username/result in your nfs 
       server(ex:172.22.22.64:/data/nfs).
  No2. Copy your coded file and dataset to floder: /data/nfs/your-username/code, 
       /data/nfs/your-username/data.
  No3. You can choose `From nfs` to mount folder by click `Add data source `.
       Input these Parameters:
```
Container path | nfs address | submit
 :-: | :-: | :-:
/code | 172.22.22.64:/data/nfs/your-username/code | &radic;
/data | 172.22.22.64:/data/nfs/your-username/data | &radic;
/log | 172.22.22.64:/data/nfs/your-username/log | &radic;
/result | 172.22.22.64:/data/nfs/your-username/result | &radic;
```bash
Then, you can use these path(/code;/data;/log;/result) to obtain your coded file, 
obtain your data, save your logs and save the result of model in Command.
```
`Example of using the path: /data`  

![example](https://github.com/IamSunGuangzhi/store/blob/master/14submit_job.PNG)

##### (3) Click `Submit`

***
### Step 3. View job`s information <a name="c-step-3"></a>
##### (1) Click `jobs`
##### (2) Select the `@Me` of `User`
##### (3) Click the name of job submitted 
##### (4) Check the information of Job config、SSH Info、Stdout log and Stderr log

***