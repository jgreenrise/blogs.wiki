# What is Amazon EKS

Amazon EKS is a fully managed container orchestration service. EKS allows you to quickly deploy a production ready Kubernetes cluster in AWS, deploy and manage containerized applications more easily with a fully managed Kubernetes service.

## Create EKS Cluster using eksctl

    eksctl create cluster --name demo-eks --region us-east-2 --nodegroup-name my-nodes --node-type t3.small --managed --nodes 2

the above command should create a EKS cluster in AWS, it might take 15 to 20 mins. The **_eksctl_**tool uses CloudFormation under the hood, creating one stack for the EKS master control plane and another stack for the worker nodes.

## Get cluster info

    eksctl get cluster --name demo-eks --region us-east-2
This should confirm that EKS cluster is up and running.

## Connect to EKS cluster

    kubectl get nodes

    kubectl get ns  

## Switching between Kubernetes Cluster

Ensure context exist in the file `cat ~/.kube/config`

`kubectl get nodes --context=iam-root-account@demoXXX.us-east-2.eksctl.io`

## Deploy Nginx on a Kubernetes Cluster  
Let us run some apps to make sure they are deployed to Kuberneter cluster. The below command will create deployment:  
  
    kubectl create deployment nginx --image=nginx  

  
## View Deployments

    kubectl get deployments

## Delete EKS Cluster using eksctl

    eksctl delete cluster --name demo-eks --region us-east-2

the above command should delete the EKS cluster in AWS, it might take a few mins to clean up the cluster.

## Update label

`kubectl --context=ctx-1 label namespace test istio-injection=on --overwrite` 
namespace/test labeled