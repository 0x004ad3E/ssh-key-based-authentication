
# SSH Key-Based Authentication: Windows to Linux 

## 1. Overview

This guide explains how to configure SSH key-based authentication to connect from a Windows machine to a Linux machine.

The goal is to:
- Generate an SSH key pair on Windows.
- Configure the Linux server to recognize the public key.
- Connect to Linux without using an account password.
- Disable password-based SSH authentication for improved security.

### SSH Key Concepts

SSH uses a public/private key pair.

| Component | Location | Purpose |
|---|---|---|
| Private key | Windows (client) | Proves your identity |
| Public key | Linux (server) | Verifies your identity |

**Important security rules:**
- Never share your private key.
- Never copy your private key to the Linux server.
- The public key can safely be distributed to multiple servers.
- Generate keys on the machine initiating the SSH connection.

## 2. Generate SSH Keys on Windows

Open PowerShell on Windows.

Generate an Ed25519 key pair:

```powershell
ssh-keygen -t ed25519
```

You will be prompted for:

1. File location: Press Enter to accept the default.
2. Passphrase: Recommended for additional security.

The keys are generated in:

```text
C:\Users\YourUsername\.ssh\
```

Two files are created:

```text
id_ed25519       # Private key
id_ed25519.pub   # Public key
```

**Remember:** The private key stays on Windows.

## 3. Configure the Linux Server

Log in to Linux using an existing login method.

### 3.1 Create the SSH Directory

The `.ssh` directory might not exist. Create it using:

```bash
mkdir -p ~/.ssh
```

Set the correct permissions:

```bash
chmod 700 ~/.ssh
```

### 3.2 Create the authorized_keys File

```bash
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

The file should be located at:

```text
/home/username/.ssh/authorized_keys
```

Replace `username` with the Linux account name.

### 3.3 Add the Public Key

On Windows PowerShell, display the public key:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

Copy the entire output.

It should look similar to:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user@windows
```

On Linux, open the authorized keys file:

```bash
nano ~/.ssh/authorized_keys
```

Paste the public key on a single line.

Save and exit.

### 3.4 Verify Ownership and Permissions

Run on Linux:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Ensure the files belong to the intended Linux user:

```bash
chown -R "$USER":"$(id -gn)" ~/.ssh
```

## 4. Test SSH Key Authentication

From Windows PowerShell, connect to Linux:

```powershell
ssh username@192.168.1.100
```

Replace:
- `username` with your Linux username.
- `192.168.1.100` with your Linux server IP address.

If everything is configured correctly, SSH should authenticate using your private key.

You might be asked for the private key passphrase. This is normal.

### Explicitly Specify the Private Key

If necessary, specify the private key manually:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" username@192.168.1.100
```

**Important:** Do not proceed to disable password authentication until key-based login has been successfully tested in a separate PowerShell window.

## 5. Disable Password-Based SSH Authentication

Once key-based authentication works, password-based SSH authentication can be disabled.

On Linux, open the SSH server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Ensure the following settings are configured:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

These settings mean:

| Setting | Value | Purpose |
|---|---|---|
| PubkeyAuthentication | yes | Enable public-key authentication |
| PasswordAuthentication | no | Disable password authentication |
| KbdInteractiveAuthentication | no | Disable keyboard-interactive authentication |

Check for configuration overrides in:

```text
/etc/ssh/sshd_config.d/
```

On systems that use configuration drop-ins, these files may override the main configuration. Check the effective settings rather than assuming the main file is the only source.

### 5.1 Validate SSH Configuration

Run:

```bash
sudo sshd -t
```

If there is no output, the configuration syntax is valid.

To inspect the effective authentication settings:

```bash
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication)'
```

Expected output:

```text
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

### 5.2 Restart the SSH Service

Ubuntu/Debian:

```bash
sudo systemctl restart ssh
```

Fedora/RHEL:

```bash
sudo systemctl restart sshd
```

Keep your existing SSH session open until you verify that a new connection works.

## 6. Verify Password Authentication Is Disabled

From Windows PowerShell, open a new connection:

```powershell
ssh username@192.168.1.100
```

This should successfully authenticate using your SSH key.

Now explicitly test password authentication:

```powershell
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no username@192.168.1.100
```

This connection should fail because password authentication is disabled.

## 7. Troubleshooting

### SSH Still Asks for the Linux Account Password

Check the following:

1. Is the public key correctly added to `~/.ssh/authorized_keys`?
2. Does the public key occupy a single line?
3. Does the `.ssh` directory have permission `700`?
4. Does `authorized_keys` have permission `600`?
5. Do the files belong to the intended Linux user?
6. Is public-key authentication enabled?

Use verbose SSH output from Windows:

```powershell
ssh -vvv username@192.168.1.100
```

This provides detailed information about the authentication process.

### Check Linux SSH Logs

Ubuntu/Debian:

```bash
sudo journalctl -u ssh -f
```

Fedora/RHEL:

```bash
sudo journalctl -u sshd -f
```

### Check SSH Service Status

Ubuntu/Debian:

```bash
sudo systemctl status ssh
```

Fedora/RHEL:

```bash
sudo systemctl status sshd
```

## 8. Final Configuration Summary

### Windows Machine

```text
C:\Users\YourUsername\.ssh\
    |
    +-- id_ed25519       # Private key
    +-- id_ed25519.pub   # Public key
```

### Linux Machine

```text
/home/username/
    |
    +-- .ssh/
          |
          +-- authorized_keys   # Contains the Windows public key
```

### SSH Server Authentication Settings

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

### Connect from Windows

```powershell
ssh username@192.168.1.100
```

---

## 9. Security Best Practices

- Use Ed25519 keys where supported.
- Protect private keys with a passphrase.
- Never transfer private keys between machines unnecessarily.
- Use restrictive permissions for SSH files and directories.
- Keep SSH software updated.
- Disable password authentication only after verifying key-based access.
- Keep an alternative server access method available.
- Consider restricting SSH access through a firewall to trusted IP addresses.

## 10. Quick Reference: Commands

| Task | Command |
|---|---|
| Generate key on Windows | `ssh-keygen -t ed25519` |
| Display public key | `Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub` |
| Create Linux SSH directory | `mkdir -p ~/.ssh` |
| Set directory permissions | `chmod 700 ~/.ssh` |
| Create authorized_keys | `touch ~/.ssh/authorized_keys` |
| Set authorized_keys permissions | `chmod 600 ~/.ssh/authorized_keys` |
| Connect to Linux | `ssh username@server-ip` |
| Validate SSH configuration | `sudo sshd -t` |
| Restart Ubuntu SSH | `sudo systemctl restart ssh` |
| Restart Fedora SSH | `sudo systemctl restart sshd` |
| Debug SSH connection | `ssh -vvv username@server-ip` |

---

**End of guide.**
