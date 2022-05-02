# Host-Only Networking

According to [the documnentation](https://www.virtualbox.org/manual/ch06.html#network_hostonly), 

```shell
echo "* 192.168.42.0/24" > /etc/vbox/networks.conf
```


***

p3 https://en.sokube.ch/post/gitops-on-a-laptop-with-k3d-and-argocd-1

bonus https://www.youtube.com/watch?v=2bzM2SP7epw

***

**Service** abstracts the Pod's IP addresses to a static service name so that the external requests.
**Ingress** is a collection of rules that allow inbound connections to reach the cluster services.