	1. Download CRPD image should look like crpd-25.2.tar
	2. Kubernetes uses containerd as runtime
	3. We have to make the CRPD image available to containerd
		○ This has to be done on each host where the container/pod will run (e.g. nuc1, nuc2 and nuc3 and not where kubectl may be executed e.g. asimha-ubuntu)
		○ Way to do that is to use an utility called CTR as folllows
	sudo ctr -n k8s.io images import crpd-25.2.tar
		○ Now verify if containerd can access it. You can do that using:
	sudo crictl images
	IMAGE                                                       TAG                     IMAGE ID            SIZE
	docker.io/calico/cni                                        v3.25.0                 d70a5947d57e5       88MB
	docker.io/calico/csi                                        v3.25.0                 f37eacbb9a295       9.08MB
	docker.io/calico/node-driver-registrar                      v3.25.0                 c14671fdda128       11.1MB
	docker.io/calico/node                                       v3.25.0                 08616d26b8e74       87.2MB
	docker.io/calico/pod2daemon-flexvol                         v3.25.0                 ed8b7bbb113fe       7.08MB
	docker.io/rancher/klipper-helm                              v0.9.12-build20251215   2d868e2f7bff1       65.5MB
	docker.io/rancher/klipper-lb                                v0.4.13                 f7415d0003cb6       5.02MB
	docker.io/rancher/local-path-provisioner                    v0.0.32                 cb584e17a5f4b       21.1MB
	docker.io/rancher/mirrored-coredns-coredns                  1.13.1                  aa5e3ebc0dfed       23.6MB
	docker.io/rancher/mirrored-library-busybox                  1.37.0                  ff7a7936e9306       2.15MB
	docker.io/rancher/mirrored-metrics-server                   v0.8.0                  b9e1e3849e070       22.5MB
	docker.io/rancher/mirrored-pause                            3.6                     6270bb605e12e       301kB
	s-artifactory.juniper.net/junos-docker-local/warthog/crpd   25.2R1.6                d6c49246e989b       194MB
	
		○ we can see the crpd image has been loaded properly
	
	Next to deploy CPRD using the manfist files:
	- crpd-nuc1.yaml
        - crpd-nuc1-volumes.yaml
        - crpd-nuc2.yaml
        - crpd-nuc2-volumes.yaml
        - crpd-nuc3.yaml
        - crpd-nuc3-volumes.yaml 
	

