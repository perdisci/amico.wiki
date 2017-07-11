These are some quick guidelines on how to start Amico after a reboot.
Notice that some minor changes may be needed to adapt these steps and parameter values to your own system configuration.

* Just to be sure, remove kernel modules (if present) and kill `irqbalance`

```
rmmod ixgbe
rmmod ixgbe_zc
rmmod pf_ring
killall irqbalance
```

* Load PF_RING and ZC driver
```
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
insmod <PATH TO>/pf_ring.ko
insmod <PATH TO>/ixgbe_zc.ko RSS=1,1,1,1
```

* Test if `pf_ring` and `ixgbe_zc` drivers have been loaded correctly:
```
lsmod | grep pf_ring
lsmod | grep ixgbe_zc
```

* Turn off NIC offloading
```
cd amico/file_dump
./util/turn_offload_off.sh <NIC-name>
```

* Check if `pf_ring` and ZC driver are working
```
zcount -i zc:<NIC name>
```

* Start `zbalance_ipc` (from screen or as demon), e.g., using:
```
zbalance_ipc -i zc:<NIC name> -c 99 -n 12 -m 1 -g 1
```

* Start file_dump
```
cd amico/file_dump
./util/start.sh
```

* Check if the `file_dump` processes are running, e.g., using top or ps

* Start Amico's logging and classification system
```
cd amico/amico_scripts
./start_amico.py
```

 


