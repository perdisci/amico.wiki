Example system configuration:

  * 12+ CPU cores (e.g., Intel Xeon E5-2687W v4 3.0GHz,30M Cache,9.60GT/s QPI,Turbo,HT,12C/24T)
  * 16 GB of RAM
  * Management interface: Intel or Broadcom 1Gbps NIC
  * Traffic mirroring interface: Intel 10Gbps NIC (e.g., Intel X520 DP 10Gb DA/SFP+ or X710 Dual Port 10Gb, SFP+)
  * 4TB of storage (e.g., 7.2K RPM SATA HD)
  * Linux OS (e.g., Ubuntu Server with Linux Kernel 4.4.0)
  * PF_RING with Intel ixgbe_zc driver

We tested AMICO on **Debian and Ubuntu **.
The following packages and libraries are needed for all modules to work properly:

  * libpcap0.8-dev (or later)
  * python 2.7 (will probably _not_ work with python 3)
  * libbind-dev
  * ethtool
  * PostgreSQL
  * python-psycopg2
  * python-socksipy
  * python-simplejson
  * python-numpy
  * python-pandas (use pip to upgrade to the latest available version)
  * python-cachetools
  * openjdk JRE 
  * Weka (included in Amico's git reporsitory; also available at http://www.cs.waikato.ac.nz/ml/weka/downloading.html)
  * dig - DNS lookup utility (this should be installed by default, but it's better to double check)

```#!/bin/bash
sudo apt-get update
sudo apt-get -y install libpcap-dev libbind-dev ethtool python-psycopg2 python-socksipy python-simplejson python-numpy default-jre postgresql postgresql-contrib unzip
wget http://prdownloads.sourceforge.net/weka/weka-3-6-13.zip
unzip weka-3-6-13.zip
```

For **RedHat** users (based on feedback from Jesse Bowling):

it seems that installing `python-socksipy` may be problematic for some versions of RH Linux. If that's the case, you can use the following workaround:

  1. go to the `amico_scripts` directory
  1. edit `util.py` and `ip2asn.py` and comment out `import socks`

As long as `socks_proxy_host = None` in your `amico_scripts/config.py` file (meaning you do not need to proxy your queries to VirusTotal, for example), you should be able to run AMICO without `python-socksipy`.