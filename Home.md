# kubeproject

Provisioning a cluster from scratch with Docker and Kubernetes

This project aims to try each different way to provision a Kubernetes cluster from scratch. There are several ways to do it, more or less long. I'll start with the longest and tedious way, configuring every aspect of the cluster, and then reducing the difficulty using designed tools to provision a Kubernetes cluster.
I'm going to split different techniques explanation across different docs.

* Introduction:
  * [Docker](https://github.com/xn3cr0nx/kubeproject/wiki/Docker)
  * [Kubernetes](https://github.com/xn3cr0nx/kubeproject/wiki/Kubernetes)

* The provisioning and building of the cluster is explained in decreasing difficulty across these files:

  * [Kubernetes The Hard Way](https://github.com/xn3cr0nx/kubeproject/wiki/Kubernetes-The-Hard-Way)
  * [Kubernetes The Kubeadm Way](https://github.com/xn3cr0nx/kubeproject/wiki/Kubernetes-The-Kubeadm-Way)
  * [Kubernetes The Kubespray Way](https://github.com/xn3cr0nx/kubeproject/wiki/Kubernetes-The-Kubespray-Way)

* After the provisioning I'm going to create a sample WordPress website running in Docker containers:

  * [Helm](https://github.com/xn3cr0nx/kubeproject/wiki/Helm)
  * [Deploying WordPress with Helm](https://github.com/xn3cr0nx/kubeproject/wiki/Deploying-WordPress-with-Helm)