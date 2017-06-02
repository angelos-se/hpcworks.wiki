Here you shall find some research / discussion on HPC related topics.

I work as an HPC admin mostly running CentOS/RHEL systems, we also depend heavily on qemu-kvm/SR-IOV for managing VMs for various teams and users. I keep this list intend to remind myself for things to consider when configuring and deploying new systems.

(List not in particular order now... hopefully I can order them according to importance during future clean up.)

# Topics #
0. NTP  
    Clustered environment, first thing first and saves you lots of trouble.
    (Service provided by chronyd on CentOS 7)
0. Kernel Same-page Merging (host/vm)  
    Disable this on both host & vm: This is useful on general purpose systems, not so on HPC systems. It causes delay while kernel scans pages for merging and page fault when pages are modified.
0. Transparent Huge Page  
    Disable this on both host & vm to be safe: Another feature that would cause kernel to scan pages. Seems to be problematic on NUMA systems when pages across NUMA zone got merged. Further investigation required on effect on SR-IOV.
0. libvirt & GlusterFS  
    Latest GlusterFS server/client can be installed from project's official repo. Libvirt cannot take care of image creation on gluster pool, this must be handled manually. Make sure gluster server and volume allows insecure port access. See: https://hpcworks.wordpress.com/2017/01/19/libvirt-failed-to-connect-to-gluster-no-such-file-or-directory/
0. tuned  
    Consider applying profiles: virtual-host / virtual-guest / network-latency / throughput-performance (Not available on all OSes)
0. sar / pcp  
    yum install sysstat pcp  
    systemctl enable sysstat pmcd pmie pmlogger
0. Torque 6  
    Enable compile time support for cgroup, pam
0. SE Linux  
    Disable this on vm and host, if you use FUSE or Lustre or any other clustered file system. If you do pure NFS then you probably can leave it on, but still much less trouble if you disable it.
0. SR-IOV  
    Added kernel command line: intel_iommu=on