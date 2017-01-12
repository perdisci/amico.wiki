Using the `experimental` branch code, AMICO can capture and classify other file types, besides Windows PE files, such as APKs, for example. To this end, you need to use `start_file_dump.py` instead of `start_pe_dump.py`.

Also, in `start_file_dump.py`, replace the following line

```
subprocess.call("""
        sudo ./file_dump -i %s -d dumps/ -f %s """ %
            (nic, bpf_filter), shell=True)
```

and add the `-J` flag to capture APKs and JARs:

```
subprocess.call("""
        sudo ./file_dump -i %s -J -d dumps/ -f %s """ %
            (nic, bpf_filter), shell=True)
```

Other file types can be captured by enabling different flags. See `./file_dump -h` for details:

```        
-J : extract JAR/APK files
-E : extract ELF files
-G : extract DMG files
-Z : extract ZIP files
-R : extract RAR files
-P : extract PDF files
-M : extract MS DOC files
```

Also, you will need to change the `amico_scripts/config.py` file, by modifying the `capture_file_types` parameter. For example, the following will enable the capturing and classification of four different file types. 

```
capture_file_types = ["EXE", "APK", "JAR", "DMG"]
```

See `extract_file.py` for available file types.

To enable the submission to VirusTotal.com of files of type other than EXE, you will need to add something like this to the `amico_scripts/config.py` file:

```
vt_submissions_ext = ["EXE", "APK", "JAR", "DMG"]
```
