## Prerequisites
You need the following tools on your Ubuntu EC2 instance or local Linux machine.
- AWS CLI
- eksctl
- kubectl
- An AWS IAM identity with sufficient EKS, EC2, CloudFormation, IAM and networking permissions

## Install tools:
### 1. AWS CLI:

```
sudo apt update
sudo apt install -y curl unzip

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### 2. Kubectl :
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

rm kubectl
```
Verify :
```
kubectl version --client
```

### 3. Eksctl :
```
ARCH=amd64
PLATFORM=$(uname -s)_$ARCH

curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz"

tar -xzf eksctl_${PLATFORM}.tar.gz -C /tmp

sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl

rm eksctl_${PLATFORM}.tar.gz
```

verify installation:
```
eksctl version
```

### 4. Configure AWS credentials
Check your AWS identity:
```
aws sts get-caller-identity
```
If you're using an EC2 instance, preferably attach an IAM instance profile (IAM role) with the necessary permissions rather than storing AWS access keys on the server.

If you're configuring AWS credentials manually:
```
aws configure
```
Provide:
- AWS Access Key ID
- AWS Secret Access Key
- Default region name (for example, ap-south-1)
- Default output format (json)

Check your region:
```
aws configure get region
```
**IAM permissions:** The identity creating the cluster needs appropriate permissions for EKS, CloudFormation, 
EC2, IAM and related networking resources. eksctl creates several AWS resources automatically.



### Create an EKS cluster using eksctl
There are two common approaches:
1. Direct command-line creation.
2. YAML configuration file (recommended because it is easier to maintain and reproduce).
For your application, I recommend the YAML approach.
Create a directory:
```
mkdir eks-setup
cd eks-setup
```
Create a configuration file:
```
vi cluster.yaml
```
Add the following configuration:
```

apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: chatapp-cluster
  region: ap-south-1

managedNodeGroups:
  - name: chatapp-nodegroup
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 1
    maxSize: 3
    volumeSize: 20
    privateNetworking: false
```

####  Validate the cluster configuration
Before creating AWS resources, validate your YAML:
```
eksctl create cluster -f cluster.yaml --dry-run
```
If the configuration is valid, create the cluster:
```
eksctl create cluster -f cluster.yaml
```

#### Verify 
After successful creation, run the following commands.
Check EKS clusters:
```
eksctl get cluster
```
Configure kubectl:
```
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name chatapp-cluster
```

### Alternative: Create EKS using a single command
You can also create a basic cluster without a YAML file:
```
eksctl create cluster \
  --name chatapp-cluster \
  --region ap-south-1 \
  --nodegroup-name chatapp-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3
```

CLuster deletion:
```
eksctl delete cluster \
  --name chatapp-cluster \
  --region ap-south-1
```
