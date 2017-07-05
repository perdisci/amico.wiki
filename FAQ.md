**Q. I see a lot of corrupt downloads when using AMICO (i.e. lot of entries in `pe_dumps` SQL table with `corrupt` flag set to `TRUE`)**

**A:** You should follow [[these steps|Tuning-Packet-Capture]] for tuning packet capture. In particular, you need to turn network offloading off. We've seen a significant decrease in packet loss after we applied those optimization steps. 

**Q. I see that AMICO's detection rate has gone down after using for a few months.**

**A:** The download behavior in your network might have evolved from the time when AMICO was first trained. We recommend frequent re-training (i.e. re-building) of models to deal with this (About once a year or so). Please follow the instructions [here](https://github.com/perdisci/amico/wiki/Training-AMICO) to retrain the model.
 
### Testing 
**Q. I am trying to test AMICO and see that there are no downloads captured by AMICO when "manual" mode is set.**

**A:** When you are testing with "manual" mode, please make sure that AMICO program is run on a different machine from the machine that simulates a user in the network. Then, set `manual_download_ip` in `file_dump/config.py` to the machine that is running AMICO in order to tell AMICO to ignore the "manual" dumps. This helps to prevent infinite download loops. But, for this to happen, the "test client" (that simulates a user) and "AMICO" should be running on different machines. 

**Q. I am trying to test AMICO and see that some of the captured files have not been sent to Virus Total (i.e. some file hashes are missing from the virus_total_submissions table).**

**A:** AMICO sends all the files that have been captured the previous day after midnight the next day. So, please make sure to let AMICO run for a day more after the last download has been made in order to ensure all files have been submitted to Virus Total for scanning (or re-scanning when appropriate).


