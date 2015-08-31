**Q. I see a lot of corrupt downloads when using AMICO (i.e. lot of entries in `pe_dumps` SQL table with `corrupt` flag set to `TRUE`)**

**A:** You should follow the steps mentioned [[here|Tuning-Packet-Capture]]. We've seen a significant decrease in packet loss after we applied those optimization steps. 