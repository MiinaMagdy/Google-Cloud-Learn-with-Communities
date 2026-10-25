# Creating a Persistent Disk

- **Official lab:** https://www.skills.google/course_templates/754/labs/597888
- **Status:** Completed

## Objectives
- In this hands-on lab, you'll learn how to create a persistent disk and attach it to a virtual machine.
- Create a new VM instance and attach a persistent disk
- Format and mount a persistent disk

## Notes and commands

- Create persistent disk:
```bash
gcloud compute disks create mydisk --size=200GB \
    --zone=$ZONE
```
- Attaching the persistent disk
```bash
gcloud compute instances attach-disk gcelab --disk mydisk --zone $ZONE
```

- SSH into the virtual machine
```bash
gcloud compute ssh gcelab --zone $ZONE
```

- Make a mount point:
```bash
sudo mkdir /mnt/mydisk
```

- format the disk with a single ext4 filesystem using the **mkfs** tool
```bash
sudo mkfs.ext4 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/scsi-0Google_PersistentDisk_persistent-disk-1
```

- mount the disk to the instance with the discard option enabled
```bash
sudo mount -o discard,defaults /dev/disk/by-id/scsi-0Google_PersistentDisk_persistent-disk-1 /mnt/mydisk
```

#### to automatically mount the disk on restart:
- Open /etc/fstab and add this line at the end:
```bash
/dev/disk/by-id/scsi-0Google_PersistentDisk_persistent-disk-1 /mnt/mydisk ext4 defaults 1 1
```

## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
