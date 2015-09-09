**Q. I see a lot of corrupt downloads when using AMICO (i.e. lot of entries in `pe_dumps` SQL table with `corrupt` flag set to `TRUE`)**

**A:** You should follow the steps [[these steps|Tuning-Packet-Capture]] for tuning packet capture. In particular, you need to turn network offloading off. We've seen a significant decrease in packet loss after we applied those optimization steps. 