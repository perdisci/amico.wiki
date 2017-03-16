These are the steps we use to tune the system for better packet capture, which in our experience dramatically decrease packet loss (using this [example deployment](https://github.com/perdisci/amico/wiki/Deployment-Example), we are able to significantly lower packet loss for traffic between 3.5Gbps to 4.5Gbps without using PF\_RING).


# Optimization Steps #

Follow these steps (tested on Ubuntu Server and Debian running on a Dell PowerEdge and Intel 1Gbps and 10Gbps cards):
  * Turn network offloading off. You can use our script [turn\_offload\_off.sh](https://github.com/perdisci/amico/tree/dev/file_dump/util) (see also [Wireshark Capture Setup](http://wiki.wireshark.org/CaptureSetup/Offloading))
  * Set IRQ affinity for each of your NICs and possible Rx queues per NIC. You can use [set\_nic\_irq\_smp\_affinity.sh](https://github.com/perdisci/amico/tree/dev/file_dump/util)
  * Pin each `file_dump` process to a different CPU. For this you can use [set\_cpu\_affinity.sh](https://github.com/perdisci/amico/tree/dev/file_dump/util)

# PF\_RING #

(**NEW_INFO**) 
[PF_RING packages](http://packages.ntop.org/) are now available. We have been successfully using PF_RING 6.5.0 with the 1Gbps [igb ZC driver](https://github.com/brammittendorff/PF_RING/tree/master/drivers/ZC/intel) and 10Gbps [ixgbe_zc driver](https://github.com/brammittendorff/PF_RING/tree/master/drivers/ZC/intel).

Steps (check also our [blog entry](https://amico-security.blogspot.com/2017/01/installing-pfring.html)):

1. Install [PF_RING package](http://packages.ntop.org/)
2. Install [Intel ZC driver](https://github.com/brammittendorff/PF_RING/tree/master/drivers/ZC/intel)
3. Load driver (e.g., you could modify [this script](https://github.com/perdisci/amico/blob/older_code/utils/pfring_modified_load_driver.sh) to fit your installation paths, etc.)
4. [Turn offload off](https://github.com/perdisci/amico/blob/dev/file_dump/util/turn_offload_off.sh) on all interfaces you use for sniffing
5. [Set IRQ affinity](https://github.com/perdisci/amico/blob/dev/file_dump/util/set_nic_irq_smp_affinity.sh) for all your sniffing interfaces (you will need to find the IRQ number for each of your interfaces, and modify the example script)
6. Compile `file_dump` with the PF_RING-aware libpcap library included in the [PF_RING package](http://packages.ntop.org/) (make sure the `-L` parameter in the [Makefile](https://github.com/perdisci/amico/blob/dev/file_dump/Makefile) points to the dir where the PF_RING-aware libpcap is located)
7. Start a `file_dump` sniffing/file-reconstruction process (see [instructions](https://github.com/perdisci/amico/wiki/file_dump-Module)) on each of the sniffing interfaces
8. [Set CPU affinity](https://github.com/perdisci/amico/blob/older_code/utils/set_filedump_cpu_affinity.sh) for the `file_dump` processes 

With `PF_RING` it is possible to use one 10Gbps interface, and create virtual (sub) interfaces on which to attach your multiple instances of `file_dump`. This can be done using `PF_RING`'s [zbalance\_ipc](http://www.ntop.org/pf_ring/how-to-promote-scalability-with-pf_ring-zc-and-n2disk/).

For instance: `zbalance_ipc -i zc:eth0 -c 99 -n 6 -m 1 -g 12` will perform flow-based load balance of traffic mirrored to interface eth0, and distribute it across six different virtual network interfaces, `zc:99@x`, where `x` is in `{0..5}`. The [file_dump start script](https://github.com/perdisci/amico/blob/dev/file_dump/util/start.sh) can then be used to start multiple instances of the `file_dump` reconstruction process, one per each `zc:99@x` interface.



(**OUTDATE_INFO**) 
If you want to try PF\_RING, you could follow our  [quick guidelines](https://github.com/perdisci/amico/tree/older_code/external_libs). However, notice that we found that there seems to be a serious bug in PF\_RING-6.0.1 and/or the modified Intel igb driver that comes with it. This may cause rare but annoying kernel panic events (it occurred with Kernel version: Linux 3.2.0-4-amd64 #1 SMP Debian 3.2.60-1+deb7u3 x86\_64 GNU/Linux)

This page also explains how to load-balance traffic among multiple dummy interfaces: [zbalance\_ipc](http://www.ntop.org/pf_ring/best-practices-for-using-bro_ids-with-pf_ring-zc-reliably/). However, this solution did not work well for us.

