Welcome to the learning-kubernetes wiki!


### The Certified Kubernetes Administrator (CKA) program
https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/ 

### Kubernetes Tasks
https://kubernetes.io/docs/tasks/

### Exam Preparation Checklist
https://docs.linuxfoundation.org/tc-docs/certification/lf-handbook2/exam-preparation-checklist

| Linux Foundation  Exam Name | Platform Option Available |
| --------------------------- | ------------------------- |
| CKA                         | Ubuntu 20.04              |

### Important Instructions: CKA and CKAD
https://docs.linuxfoundation.org/tc-docs/certification/tips-cka-and-ckad 

​ | ​ | **CKA Clusters** | ​
-- | -- | -- | --
**Cluster** | **Members** | **CNI** | **Description**
k8s | 1 master, 2 worker | flannel | k8s cluster
hk8s | 1 master, 2 worker | calico | k8s cluster
bk8s | 1 master, 1 worker | flannel | k8s cluster
wk8s | 1 master, 2 worker | flannel | k8s cluster
ek8s | 1 master, 2 worker | flannel | k8s cluster
ik8s | 1 master, 1 base node | loopback | k8s cluster − missing workernode

* **Command-line tools:**
  * `kubectl` with `k` alias and Bash autocompletion
  * `jq` for YAML/JSON processing
  * `tmux` for terminal multiplexing
  * `curl` and `wget` for testing web services
  * `man` and man pages for further documentation
  * `openssl` 
  * `grep` [GNU Grep 3.8](https://www.gnu.org/software/grep/manual/grep.html)

* The CKA & CKAD environments are currently running etcd v3.5.
* The CKA environment is currently running Kubernetes v1.26.

### Open Source Curriculum for CNCF Certification Courses
https://github.com/cncf/curriculum

### Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours]
https://www.youtube.com/watch?v=X48VuDVv0do

### O'Reilly Certification Guide: Certified Kubernetes Administrator (CKA)
https://learning.oreilly.com/certifications/guides/Certified-Kubernetes-Administrator-(CKA)/0636920820789/


`alias k=kubectl`\
`export do="-o yaml --dry-run=client"`
