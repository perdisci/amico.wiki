1. I see a lot of corrupt downloads when using AMICO (i.e. lot of entries in `pe_dumps` SQL table with `corrupt` flag set to `TRUE`)

You should follow the steps mentioned [here](https://github.com/perdisci/amico/wiki/Tuning-Packet-Capture). We've seen significant decrease in packet loss after we applied these optimization steps. 