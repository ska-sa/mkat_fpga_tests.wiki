Edit /etc/sysctl.conf and add the following lines:
~~~
# Bigger buffers (to make 40Gb more practical). These are maximums, but
# the default is unaffected.
net.core.wmem_max=268435456
net.core.rmem_max=268435456
net.core.netdev_max_backlog=10000

# Avoids problems with multicast traffic arriving on non-default interfaces
net.ipv4.conf.default.rp_filter=0
net.ipv4.conf.all.rp_filter=0

# Force IGMP v2 (required by CBF switch)
net.ipv4.conf.all.force_igmp_version=2
net.ipv4.conf.default.force_igmp_version=2

# Increase number of multicast groups permitted
net.ipv4.igmp_max_memberships = 1024
~~~