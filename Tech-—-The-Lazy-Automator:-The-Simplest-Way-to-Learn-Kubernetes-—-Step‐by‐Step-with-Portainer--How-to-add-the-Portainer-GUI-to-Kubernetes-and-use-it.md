https://youtu.be/zSEi7MpU370?si=L49uJpaVBptqUVYn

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
Portainer Website: [https://docs.portainer.io/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbUJLQXpvNjFrdGNzbnZmMVFNUzBhbXlyT210d3xBQ3Jtc0tuSU85d2hkYm13LWlXSzJ3QnBObUxyRlNIUnFrSE05RXNBTVVPVnR2a0J5UXFVd3JPdWYwcnI3b1pHeU5sQUxYRzlJeDhKRTRjczQyNU1odkExM04zeG41bUlJWkZlTzJkV3M3NDdudVEwbDF1a3M3RQ&q=https%3A%2F%2Fdocs.portainer.io%2F&v=zSEi7MpU370)
K3s Website: [https://k3s.io](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbGI5MUdESVFGSHYwbld1Ylc3eXpZOW00RVVTQXxBQ3Jtc0tuODRvS0EwV2llLXRGMV9ReEFYbGhkTFM0am52cXBJY19INTRoSG1KcDlMdkxQSV9RYVZQYW9HaS13TDh3MWxEMUJvc1hhUnZrcjJFbFNwTk53cXlRb015aHY2dEp6S3VxYWpST1N6QXN1T2VyNVlNdw&q=https%3A%2F%2Fk3s.io%2F&v=zSEi7MpU370)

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

Install K3s - sudo curl -sfL [https://get.k3s.io]
(https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqazFhSTl5RmtFVjRiVmxNenZMYzdEOFQtTnlrZ3xBQ3Jtc0tuTWlTVm5uNF80WXRaWWVVaS1tbjZVZk5WbFZEY1VfTGRNc0lXaW13OGx1SkNJQmEtck1DZ053em9qWTFFeUF6MU5TcDd0eG5QVG5zdkFQclRoUDUwMWlsNWg4ZkxhNHVyQ3RScHFMV2gzU0hvSXZpNA&q=https%3A%2F%2Fget.k3s.io%2F&v=zSEi7MpU370) | sh -

Check the available Kubernetes nodes - sudo k3s kubectl get node

Deploy Portainer - sudo kubectl apply -n portainer -f [https://downloads.portainer.io/ee-lts...]
(https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbFFPQlptNmhsRnhMV0l2ZnFrNFMzbzBLUDBGQXxBQ3Jtc0trcHRSMm9ZakVDVkJrZnh4WldXV3dSOVhoeFlYckJkeHdLcWFXZXpRQkw5YnZnV0FiM0JkbkRmaVVqSVJJUXVNWkRSQWRjUUl6bEMyS0tOQlJOTk5YNVZEcndpdm92N0V6akhuVXk2QXc0RW5HbE1OUQ&q=https%3A%2F%2Fdownloads.portainer.io%2Fee-lts%2Fportainer.yaml&v=zSEi7MpU370)

Extract the Node token - sudo cat /var/lib/rancher/k3s/server/node-token

Add an agent Node in the Cluster - curl -sfL [https://get.k3s.io]
(https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbVZkTWdxYW55VXRjRkwzOGxFNGF3M0dzYmhNZ3xBQ3Jtc0tsMm1hNzdQSXZzUmZXYWxmXzRDekQtMGxvMFRhcXBlQjBaWV8wZDVUbEVRd0pjUlJYc0dPTnk5by1kam1Sclk2eHlXSU5JcHMtbjR2ZEppMEJmd0hNU1BkVnZ4NFFfYnBkcm9EUkpSdVBURkdraTZ3dw&q=https%3A%2F%2Fget.k3s.io%2F&v=zSEi7MpU370)

 | K3S_URL=https://myserver:6443 K3S_TOKEN=mynodetoken sh -



