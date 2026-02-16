https://youtu.be/zSEi7MpU370?si=L49uJpaVBptqUVYn

Install Portainer CE on your Kubernetes environment

https://docs.portainer.io/start/install-ce/server/kubernetes/baremetal

Portainer GUI @ http://192.168.1.200:30777 

3,676 views  Mar 18, 2025  [#Kubernetes](https://www.youtube.com/hashtag/kubernetes) [#Portainer](https://www.youtube.com/hashtag/portainer)
In this video, we set up Kubernetes from scratch and use Portainer to simplify its management with an intuitive web interface. You’ll see how to install Kubernetes, deploy Portainer, and then easily deploy applications, monitor workloads, and scale services across multiple nodes. We’ll also explore high availability by adding nodes to the cluster and distributing workloads seamlessly. 

What you will learn
✓ How to set up Kubernetes using K3s on a virtual machine
✓ Installing and accessing Portainer for Kubernetes management
✓ How to deploy applications through Portainer’s web interface
✓ Adding multiple nodes to a Kubernetes cluster
✓ Achieve high availability by running replicas across nodes
✓ Scaling up applications easily within Kubernetes using Portainer

Timestamps
[00:00](https://www.youtube.com/watch?v=zSEi7MpU370) - Why Kubernetes with Portainer
[01:28](https://www.youtube.com/watch?v=zSEi7MpU370&t=88s) - Setting up Environment
[04:26](https://www.youtube.com/watch?v=zSEi7MpU370&t=266s) - Install Kubernetes in VM
[05:20](https://www.youtube.com/watch?v=zSEi7MpU370&t=320s) - Deploy Portainer
[07:48](https://www.youtube.com/watch?v=zSEi7MpU370&t=468s) - Deploy an application
[11:40](https://www.youtube.com/watch?v=zSEi7MpU370&t=700s) - Add multiple nodes
[20:03](https://www.youtube.com/watch?v=zSEi7MpU370&t=1203s) - Scale up in Kubernetes

Resources
Portainer Website: [https://docs.portainer.io/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFd1VHhXTWQ2azdhVm1MdUNYaVJUQzdlNjUxd3xBQ3Jtc0trRXc0dG5PYzdXZGhWajFYazgwNGJhMHl2TDFhUGZRZmVlVlV5RThabFpsSHZ4MUw0SzdIX09QVHNzUWVZSVZ6ZkdsZGhXODFraWt4azd4WVk4eGFLMzNKSzhqTFhqc3ExS1JzdUk1QnZUQ2dpS3pPMA&q=https%3A%2F%2Fdocs.portainer.io%2F&v=zSEi7MpU370)
K3s Website: [https://k3s.io](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbmFhVlNaaFVuanpiSlJ1NTY5R0tWbGFQOW9sZ3xBQ3Jtc0trb3B6UnYzVjd6SXB6R25xLXRZdFlfbTV5Q1Y2WEhNbzRwSWRNNm9mVU5ocnM0ZWpCdm1sLVNOWG1XSmQtUGdsOGQtU19qdE9oalVWYzlnMVcyVUdYWTYwQWdRcEdHcS1GbTdneExFbGxrLW5yWlJRSQ&q=https%3A%2F%2Fk3s.io%2F&v=zSEi7MpU370)

Commands and Codes
Update VM - sudo apt update && sudo apt upgrade -y
Disable SWAP - sudo swapoff -a
Modify Hostname - sudo hostnamectl set-hostname [name]
Find the Network configuration file - ls /etc/netplan
Modify Network configuration file - sudo nano etc/netplan/[file name]

Code snippet to set static IP address:
dhcp4: no
addresses: [VM IP address]
routes:
     to: default
     via: [VM gateway]
 nameservers:
     addresses:
8.8.8.8
8.8.4.4

Apply the network plan - sudo netplan try
Install K3s - sudo curl -sfL [https://get.k3s.io](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqazdwU2pVcWNuQjdvMEI2eXA1Y3RoUmVVR29XQXxBQ3Jtc0tsNkpxekpkcENxQzhFSkg0MUdGUnZlc1hPTmRfbFNrM2xWV2lpS3lmSjRRSmtOTEtrY1p6aDlIUjVGWXhlZzRnZHFaN0VWVUxpNHZ5MWRiMHJxTjFYdnhMQ0R6eUlaV0luZTNGb28yTVJTRmtEYTNyQQ&q=https%3A%2F%2Fget.k3s.io%2F&v=zSEi7MpU370) | sh -
Check the available Kubernetes nodes - sudo k3s kubectl get node
Deploy Portainer - sudo kubectl apply -n portainer -f [https://downloads.portainer.io/ee-lts...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqblBRMEc2Z0c5MnlDcFZSRHlhVTFpQmNTblVkd3xBQ3Jtc0tsWlFMYnNtWUJPa1d0aGllRWVHRVpBZHRscFlZQlVkZnNYQWpDNEdoUWZjNldwcmdSOXg4OWRyalpZczRraGJiV3NHOWNzR1NOWktmXzBISE9jM1FfSWYtdnhvYm9DUmlacWNHY2hYR2hjV29MUFRWdw&q=https%3A%2F%2Fdownloads.portainer.io%2Fee-lts%2Fportainer.yaml&v=zSEi7MpU370)
Extract the Node token - sudo cat /var/lib/rancher/k3s/server/node-token
Add an agent Node in the Cluster - curl -sfL [https://get.k3s.io](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbTlVNVI1RVpHMC1IN1dUU182cnA2VUZsd2RHUXxBQ3Jtc0tsanJKTVllaklwdzJXR1pnNi1vY0JwX3NwQkVmX1h2c2tMMWg2bW9qN3l2dHBwWnd6RzJ4WWdhaDNLNTVqcEVuT1NLTDh5bFR2NHc5Q1o1RGpiODNwNTRGTVB6VFV1Uk5zZU1qYWJxWFBQLW42VDBmdw&q=https%3A%2F%2Fget.k3s.io%2F&v=zSEi7MpU370) | K3S_URL=https://myserver:6443 K3S_TOKEN=mynodetoken sh -