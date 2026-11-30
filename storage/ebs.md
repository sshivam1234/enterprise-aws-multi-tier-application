# **Amazon EBS Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Elastic Block Store (Amazon EBS) is a block-level storage service provided by AWS.

It provides persistent storage volumes that can be attached to EC2 instances.

In this project, an EBS volume was created, attached to an EC2 instance, formatted with the XFS filesystem, and mounted to a directory.

## **2. What is Amazon EBS?**

Amazon EBS provides block storage for EC2 instances.

It is commonly used for:

- Operating system storage.
- Application data.
- Database storage.
- File storage.
- Persistent data storage.

EBS volumes retain their data independently of the running state of an EC2 instance, subject to the volume's lifecycle and deletion settings.

## **3. EBS Configuration Workflow**

The practical workflow followed in this project:

1. Create an EBS volume.
2. Select the required Availability Zone.
3. Attach the volume to an EC2 instance.
4. Verify the attached disk.
5. Create a filesystem.
6. Create a mount directory.
7. Mount the volume.
8. Verify the mounted filesystem.
9. Configure persistent mounting using UUID.

## **4. Create an EBS Volume**

### **Steps**

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select **Elastic Block Store → Volumes**.
4. Click **Create volume**.
5. Select the required volume type and size.
6. Select the same Availability Zone as the target EC2 instance.
7. Create the volume.

**Important:** An EBS volume must be in the same Availability Zone as the EC2 instance to which it is attached.

## **5. Attach EBS Volume to EC2**

### **Steps**

1. Open the EBS Volumes section.
2. Select the created volume.
3. Click **Actions → Attach volume**.
4. Select the target EC2 instance.
5. Confirm the attachment.

After attachment, the EBS volume becomes available as a block device inside the EC2 instance.

## **6. Verify the Attached Disk**

Connect to the EC2 instance and execute:

```bash
lsblk
```

This command displays available block devices and their partition information.

To check filesystem information:

```bash
df -hT
```

This command displays mounted filesystems, their types, sizes, and available space.

## **7. Create an XFS Filesystem**

Before using a new EBS volume, a filesystem must be created on it.

The project used the XFS filesystem.

Command:

```bash
sudo mkfs -t xfs /dev/DEVICE_NAME
```

Replace `DEVICE_NAME` with the actual device identified using `lsblk`.

**Important:** Formatting a device can erase existing data. Verify the correct device before executing this command.

## **8. Create a Mount Directory**

Create a directory where the EBS volume will be mounted.

Example:

```bash
sudo mkdir -p /data
```

The `/data` directory will be used as the mount point.

## **9. Mount the EBS Volume**

Mount the formatted EBS volume:

```bash
sudo mount /dev/DEVICE_NAME /data
```

Verify the mount:

```bash
df -hT
```

Check the block device:

```bash
lsblk
```

The EBS volume should now appear as mounted at `/data`.

## **10. Configure Persistent Mounting Using UUID**

By default, a manually mounted filesystem may not automatically mount after an instance restart.

To configure persistent mounting, use the filesystem UUID.

### **Step 1: Find the UUID**

```bash
sudo blkid
```

This command displays filesystem information, including UUIDs.

### **Step 2: Edit /etc/fstab**

Open the configuration file:

```bash
sudo vi /etc/fstab
```

Add an entry using the actual UUID and mount point:

```text
UUID=YOUR-UUID /data xfs defaults,nofail 0 2
```

Replace `YOUR-UUID` with the actual filesystem UUID.

### **Step 3: Test the Configuration**

Run:

```bash
sudo mount -a
```

This command attempts to mount filesystems configured in `/etc/fstab`.

Verify:

```bash
df -hT
```

If there are no errors, the configuration can be considered successfully tested.

## **11. Important Linux Commands**

| Command | Purpose |
|---|---|
| `lsblk` | Displays block devices |
| `df -hT` | Displays mounted filesystem usage |
| `sudo blkid` | Displays filesystem UUIDs |
| `sudo mkfs -t xfs` | Creates an XFS filesystem |
| `sudo mkdir -p /data` | Creates the mount directory |
| `sudo mount` | Mounts a filesystem |
| `sudo umount` | Unmounts a filesystem |
| `sudo mount -a` | Mounts filesystems configured in `/etc/fstab` |

## **12. EBS Volume Detachment**

An EBS volume can be detached from an EC2 instance when it is no longer required.

### **Steps**

1. Unmount the filesystem from Linux.
2. Open the AWS EC2 console.
3. Navigate to **Elastic Block Store → Volumes**.
4. Select the volume.
5. Choose **Actions → Detach volume**.
6. Confirm the operation.

Unmount command:

```bash
sudo umount /data
```

**Important:** Do not detach a volume while it is actively being used. Verify that the filesystem is no longer in use before detaching it.

## **13. Troubleshooting Scenarios**

### **Scenario 1: EBS Volume Not Visible**

Possible causes:

- Volume is not attached.
- Wrong EC2 instance was selected.
- Device information has not been refreshed.

Useful command:

```bash
lsblk
```

### **Scenario 2: Mount Command Fails**

Possible causes:

- Filesystem is not created.
- Incorrect device name.
- Mount directory does not exist.
- Filesystem or device is already in use.

Useful commands:

```bash
lsblk
df -hT
sudo blkid
```

### **Scenario 3: Volume Does Not Mount After Reboot**

Possible causes:

- Incorrect UUID in `/etc/fstab`.
- Incorrect mount point.
- Invalid filesystem type.
- Configuration error in `/etc/fstab`.

Solution:

Verify the UUID and configuration, then test with:

```bash
sudo mount -a
```

## **14. Security and Best Practices**

- Take EBS snapshots for backup and recovery.
- Use encryption for sensitive data.
- Verify the device name before formatting.
- Use UUIDs for persistent mounting.
- Avoid detaching volumes while they are in use.
- Monitor EBS volume capacity and performance.
- Follow the principle of least privilege when managing EBS resources.

## **15. Limitations and Future Improvements**

Possible improvements include:

- Automating EBS volume creation and attachment.
- Scheduling EBS snapshots.
- Implementing backup and recovery testing.
- Monitoring volume performance through CloudWatch.
- Exploring different EBS volume types.
- Testing volume expansion and filesystem resizing.

## **16. Conclusion**

Amazon EBS provides persistent block storage for EC2 instances.

In this project, an EBS volume was created, attached to an EC2 instance, formatted with XFS, and mounted to `/data`.

The UUID was used in `/etc/fstab` to configure persistent mounting.

This practical demonstrates AWS block storage management and essential Linux disk administration operations.
