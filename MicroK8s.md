
### reference
- [ubuntu guide](https://ubuntu.com/tutorials/how-to-kubernetes-cluster-on-raspberry-pi)
- [kubernetes.io](https://kubernetes.io/blog/2019/11/26/running-kubernetes-locally-on-linux-with-microk8s/)

### init setup
- prepare cgroup config
```
sudo vi /boot/firmware/cmdline.txt

// add to head "cgroup_enable=memory cgroup_memory=1"
```

- reboot
```
sudo reboot
```

- install
```
sudo snap install microk8s --classic
```

- add alias
```
sudo snap alias microk8s.kubectl kubectl
sudo snap alias microk8s.kubectl k
```

- uninstall
```
sudo snap remove microk8s
```

### Discovering MicroK8s

  Quick intro to the MicroK8s command line:

- start

  The start command will start all enabled Kubernetes services: `microk8s.start`

- inspect

  The inspect command will give you the status of services in report tarball: `microk8s.inspect`

- status

  The inspect command will give you the status of services in stdout: `microk8s.status`

- stop

  The stop command will stop all Kubernetes services: `microk8s.stop`

- add-ons

  You can easily enable Kubernetes add-ons, eg. to enable “kubedns”: `microk8s.enable dns`

- cluster-info

  To get the status of the cluster: `microk8s.kubectl cluster-info`

  MicroK8s is easy to use and comes with plenty of Kubernetes add-ons you can enable or disable.