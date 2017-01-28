In this page, we briefly describe how the `file_dump` module works, and list its command list options. 

Notice that in the [older_code branch](https://github.com/perdisci/amico/tree/older_code) you can find a version of this module, called `pe_dump`, which allows for capturing only Windows PE files.

# Intro #
`file_dump` is the component of AMICO that performs HTTP flow reconstruction and extract executable files from network traffic. Notice that by default `file_dump` will ignore any file larger than 2MB. This can be changed using the `-K` command line option (see below).


# Command Line Options #

```

$ ./file_dump -h

Usage: ./file_dump [-i NIC] [-r pcap_file] [-A] -d dump_dir [-f "pcap_filter"] [-L lru_cache_size] [-K max_dump_file_size (KB)] [-D debug_level] 

         -i : Use to specify network interface (e.g., -i eth0)
         -r : Read from .pcap file instead of NIC (e.g., -r file.pcap)
         -A : If specified, this flag will turn off the on-the-fly srcIP anonymization
         -d : Director where raw HTTP respnoses containing reconstructed files are stored (e.g., -d ./dumps
         -f : Specify BPF filter (e.g., -f "tcp port 80")
         -L : Change LRU cache size (default = 10000 entries)
         -K : Change max accepted reconstructed file size, in KB (e.g., -K 1024)
         -D : Specify debug_level (value from 0-4)
         -J : extract JAR/APK files
         -E : extract ELF files
         -G : extract DMG files

```


# Signals #

**SIGUSR1**

`SIGUSR1` causes `file_dump` to print a number of statistics regarding the packets received, packets lost, cumulative number of tracked TCP flows, number of PE flows observed, etc.

The output should look something like this:

```
----------------------------------
36087298 packets received by filter
0 packets dropped by kernel
161805 number of new half-open (SYN) tcp flows
149535 number of new (SYN ACK) tcp flows
78630 number of new http flows
3 number of new PE flows
----------------------------------
```


**SIGUSR2**

`SIGUSR2` causes `file_dump` to evict stale TCP flows from the LRU cache. All entries with a `TTL > MAX_LRUC_TTL` will be evicted from the cache. If an evicted TCP flow appeared to contain an executable file, the file will be dumped on disk.

The output should look something like this:

```
----------------------------------
LRU cache size (before cleaning) = 29968
LRU cache size (after cleaning) = 3060
----------------------------------
```