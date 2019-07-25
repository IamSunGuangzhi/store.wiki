
## How to use OpenPAI system

### Index
- [Step 1. login OpenPAI](#c-step-1)
- [Step 2. submit jobs without nfs](#c-step-2)
- [Step 3. submit jobs with nfs](#c-step-3)
- [Step 4. view job`s information](#c-step-4)


***

### Step 1. Login the OpenPAI system. <a name="c-step-1"></a>
##### (1) Access the [shannon OpenPAI](http://pai.shannonai.com)
##### (2) Click `sigin in`
##### (3) Input the username and password
```bash
Note:the username is the name of LDAP. And the password is `username2018!`
```

***

### Step 2. Submit jobs without nfs. <a name="c-step-2"></a>
##### (1) Click `Submit jobs`
##### (2) Input the parameter:
- **jobName** is the name of current job. It must be unique in each user account. A meaningful name helps managing jobs well.

- **image** is the name of your own images or the base environment `harbor.shannonai.com/shannon-train/train:v0.0.2`.  
```bash
The environment of harbor.shannonai.com/shannon-train/train:v0.0.2:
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

- **virtualCluster** Without modification.  

- **taskRoles** defines different roles in a job.

  For single server jobs, there is only one role in taskRoles.

  For distributed jobs, there may be multiple roles in taskRoles. For example, when TensorFlow is used to running distributed job, it has two roles, including parameter server and worker.

- **taskRoles/name** is the name of task role and it's used in environment variables in distributed jobs.

- **taskRoles/taskNumber** is number of instances of this task role. In single server jobs, it should be 1. In distributed jobs, it depends on how many instances are needed for a task role. For example, if it's 8 in a worker role of TensorFlow. It means there should be 8 Docker containers for the worker role.

- **taskRoles/cpuNumber**, **taskRoles/memoryMB**, **taskRoles/gpuNumber** are easy to understand. They specify corresponding hardware resources including the number of CPU core, MB of memory, and number of GPU.

- **taskRoles/command** is the command to run in this task role. It can be multiple commands, and joint by `&&` like in terminal. 

##### (3) Click `Submit`

`Example：`  

![example](https://github.com/IamSunGuangzhi/store/blob/master/submit_jobs.PNG)

***
### Step 3. Submit jobs with nfs. <a name="c-step-3"></a>
##### (1) Click `Submit NFS job`
##### (2) Input the parameter:
- **Job Type** is the type of job. you can select Single Task Template、Tensorflow 1.10.0 (Single Task) and Tensorflow 1.10.0 (Distributed).

- **Job Name** is the name of current job. It must be unique in each user account. A meaningful name helps managing jobs well.

- **image** is the name of your own images or the base environment `harbor.shannonai.com/shannon-train/train:v0.0.2`.  

- **virtualCluster** Without modification.  

- **GPU Number** is the GPU number of job. 

- **Command & Parameter** is the command to run in this task role. It can be multiple commands, and joint by `&&` like in terminal. 

- **Mount Directories** is the mount directories.   

information | Path on storage server | Path inside container
 :-: | :-: | :-:
store the code | /nfs-dir/dev/users/your-username/work | /work
store the data | /nfs-dir/dev/data/ | /data
store the logs | /nfs-dir/dev/users/your-username/jobs/your-job-name | /job

```
Note：If you want to change the cpuNumber and memoryMB, you should click `Advanced` to 
change the number of cpuNumber and memoryMB. In the end, you should click `Submit`.
```

`Example：`  

![nfs-example](https://github.com/IamSunGuangzhi/store/blob/master/submit_nfs_jobs.PNG)

***
### Step 4. View job`s information <a name="c-step-4"></a>
##### (1) Click `jobs`
##### (2) Select the `@Me` of `User`
##### (3) Click the name of job submitted 
##### (4) Check the Job config、SSH Indo、Stdout and Stderr

***