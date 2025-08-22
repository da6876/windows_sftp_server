Creating an **SFTP (SSH File Transfer Protocol) server** on Windows can be done in a few different ways. The most common and secure method is using the built-in **OpenSSH Server** feature in Windows 10/11 or Windows Server 2019 and later.

Here’s a step-by-step guide to setting up an **SFTP server on Windows** using **OpenSSH**:

---

## ✅ **Step 1: Install the OpenSSH Server**

### On Windows 10/11 or Windows Server:

1. **Open Settings > Apps > Optional Features**
2. Scroll down and click **“Add a feature”**
3. Search for **“OpenSSH Server”**, select it, and click **Install**
4. Wait for it to finish installing

---

## ✅ **Step 2: Start and Enable the OpenSSH Server**

1. Open **PowerShell as Administrator**
2. Run the following commands:


```bash
# Start the SSH server
Start-Service sshd

# Set it to start automatically with Windows
Set-Service -Name sshd -StartupType 'Automatic'
```


## ✅ **Step 3: Allow SSH Through the Firewall**

```bash
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

## ✅ **Step 4: Create a User for SFTP Access**

You can create a local Windows user to use SFTP:
```bash
net user sftpuser YourPasswordHere /add
```
🔒 Use a strong password, or create the user via `Computer Management` for better control. 

## ✅ **Step 5: Restrict User to SFTP Only (Optional but Recommended)**

To prevent the user from accessing SSH shell (for SFTP only), do the following:

1. Open the SSH config file:
```bash
Notepad "C:\ProgramData\ssh\sshd_config"
```
2. Add the following block at the end of the file:
```bash
Match User sftpuser
    ForceCommand internal-sftp
    PasswordAuthentication yes
    ChrootDirectory C:\sftp-root
    PermitTunnel no
    AllowAgentForwarding no
    AllowTcpForwarding no
    X11Forwarding no
```
3.**Create the chroot directory** and set correct permissions: 
```bash
# Create root folder
New-Item -ItemType Directory -Path C:\sftp-root

# Set ownership to SYSTEM
icacls "C:\sftp-root" /setowner "SYSTEM"
icacls "C:\sftp-root" /grant "sftpuser:(OI)(CI)RX"
```
4. Restart the SSH service:
```bash
Restart-Service sshd 
```
✅ **Step 6: Test the SFTP Server** 
From another machine (or using a tool like FileZilla):

* Host: `Your-Windows-IP`
* Protocol: `SFTP`
* Port: `22`
* Username: `sftpuser`
* Password: `YourPasswordHere`
## ✅ **Optional: Use FileZilla Server for GUI**

If you prefer a graphical interface and easier management, you can use **FileZilla Server**, which supports FTP and FTPS but not native SFTP. If you specifically need **SFTP over SSH**, stick with OpenSSH or use **third-party tools like**:

* **Bitvise SSH Server**
* **CoreFTP Server**
* **Rebex Tiny SFTP Server** (for testing)