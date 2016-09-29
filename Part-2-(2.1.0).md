If you downgrade to 2.1.0 on a 2DS and left Wireless Communication off, you can re-enable the wireless by removing the battery for several seconds then booting back up.

**Never format a 2DS while on a version <6.0.0 or you will be unable to complete initial setup and will BRICK!**

#### Overview of steps

In this section, we will be flashing your console's [CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) partition to 2.1.0 in order to take advantage of an oversight in 2.1.0 for the purpose of extracting the [OTP](OTP-Info) unique to your console. This OTP file is required to install arm9loaderhax, and **cannot** be shared with other consoles.

This is accomplished by [installing a premade ctrtransfer image](https://www.reddit.com/r/3dshacks/comments/4zhe4a/) containing 2.1.0, copying your console specific files (such as `moveable.sed` and `SecureInfo_A`) to it, then fixing the title databases.

The OTP is a requirement to use arm9loaderhax on the Old 3DS, while the New 3DS uses an exploit in the way keys are encrypted on the device in order to install arm9loaderhax without the OTP.

#### What you need

* You will need to have booted into Decrypt9 via one of the [Part 1 - arm9](Part-1-(arm9)) entrypoints
* The 2.1.0 ctrtransfer image for your device and region     
*(if your device is not from one of these regions, just pick one)*:
  +    <a href="https://plailect.github.io/Guide/2.1.0-4E_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 2.1.0 - EUR - ctrtransfer</a> ([mirror](https://mega.nz/#!Z8tRWayJ!10NZ5XMLSnxZGbCoWJV_gpIFijGqoTGVypxZhnD5jwI)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDTXA2NnhJam5rek0))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4J_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 2.1.0 - JPN - ctrtransfer</a> ([mirror](https://mega.nz/#!Qg8hDI4A!UYWnbirgP8s1rOHhNvYRxNeg1o2GiWQwXqDlZU5ujEo)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDMW45Z3dSZE1EazQ))    
  +    <a href="https://plailect.github.io/Guide/2.1.0-4U_ctrtransfer_o3ds.torrent" target="_blank">Old 3DS or 2DS 2.1.0 - USA - ctrtransfer</a> ([mirror](https://mega.nz/#!V1ETXBbQ!FkHKgyYChauQmkwLb3Y8QpjHKbDJBl8sxj_EtGjEEos)) ([mirror](https://drive.google.com/uc?export=download&id=0BzPfvjeuhqoDQ3dNdFRYTE53RnM))

#### Instructions

You should be in Decrypt9 for these steps. If you are not in Decrypt9, follow [Part 1 - arm9](Part-1-(arm9))

1. Press (Select) on the main menu to eject your SD card, then put it in your computer
2. Copy the 2.1.0 `.bin` and `.bin.sha` from the ctrtransfer zip to the `/files9/` folder on your SD card
3. Reinsert your SD card into your 3DS
4. Go to "SysNAND Options", then "CTRNAND Transfer", then "Auto CTRNAND Transfer"
5. Select the 2.1.0 ctrtransfer image when prompted by pressing (A)
6. **Backup SysNAND to `NANDmin.bin` when prompted by pressing (A)**
     + If you don't have enough space and this is skipped, just continue with the instructions; Part 3 accounts for this possibility
7. Allow the transfer process to proceed automatically, this may take some time
8. Once the transfer is complete, press (B) to go back
9. Press (Select) to eject your SD card
9. Delete the 2.1.0 ctrtransfer image `.bin` and `.bin.sha` from the `/files9/` folder on your SD card
10. Leave your SD card out of your 3DS
11. Press (Start) to reboot with no SD card inserted
    + You can insert the SD card on 2.1 after the device has reached the home menu, but it will not complete the bootup process if you insert it before then

___

*(Screen distortions or discolorations are normal for some devices while on 2.1.0, they will go away once you restore your backup)*

Continue from [Part 3 - a9lh](Part-3-(a9lh)).
