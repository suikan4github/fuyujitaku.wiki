The usual laptop PC resumes from hibernation automatically when the user opens the lid.

This is useful for Windows 11, which decrypts BitLocker automatically with TPM. But this is not good for Linux with LUKS encryption. 

The Linux system with LUKS encryption waits for the correct password without a timeout. So, if the system misunderstand the lid is open coincidentally, the PC will keep waiting for the password until the battery gets empty. This is very bad. 

Some users may want to forbid this Lid Open Resume function. Unfortunately, some PC doesn't allow disabling this functionality from the UEFI firmware. Then, the user needs to forbid from using Linux. 

To make it happen, we can trick the PC: "This is not hibernation. This is shut down. 

This is able to set the HibernateMode parameter in the /etc/systemd/sleepd.conf. In the PC configured by Fuyujitaku, the user can add `HibernateMode=shutdown platform` to the /etc/systemd/sleep.conf.d/hibernate.conf.

```
[Sleep]
HibernateDelaySec=86400
HibernateMode=shutdown platform
```
