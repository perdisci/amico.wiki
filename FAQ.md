**Q. I see a lot of corrupt downloads when using AMICO (i.e. lot of entries in `pe_dumps` SQL table with `corrupt` flag set to `TRUE`)**

**A:** You should follow [[these steps|Tuning-Packet-Capture]] for tuning packet capture. In particular, you need to turn network offloading off. We've seen a significant decrease in packet loss after we applied those optimization steps. 

**Q. I am trying to test AMICO and see that there are no downloads captured by AMICO when "manual" mode is set.**

**A.** When you are testing with "manual" mode, please make sure that AMICO program is run on a different machine from the machine that simulates a user in the network. Then, set `manual_download_ip` in `file_dump/config.py` to the machine that is running AMICO in order to tell AMICO to ignore the "manual" dumps. This helps to prevent infinite download loops. But, for this to happen, the "test client" (that simulates a user) and "AMICO" should be running on different machines. 