### cluster autoscaler
- when use flux, it will easy to use new cluster scale with old cluster

### aws-auth missing role
- eksctl with adjust role when add and delete node group, if aws-auth apply without diff, may lost role and disconnect from master

### NAT problem easy to happen 5xx, need try to reduce NAT
- external traffic policy : local
