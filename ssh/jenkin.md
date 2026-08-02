# Accessing Jenkins (Private Subnet) via Bastion Host — SSH Tunnel

## Architecture

```
Your Local Machine
  └── pipeline-studio-prod-jump-key.pem
  └── ssh -L 8080:jenkins-private-ip:8080
         └── Bastion (Public Subnet) 44.198.122.181
                └── Jenkins EC2 (Private Subnet) 10.0.11.114:8080
```

Traffic never leaves AWS internally. Your browser hits `localhost:8080`, which is forwarded through the bastion to Jenkins.

---

## Prerequisites

- `.pem` key file on your local machine
- Bastion SG allows port 22 inbound from your IP
- Jenkins SG allows port 8080 inbound from **bastion's SG** (not 0.0.0.0/0)
- EC2 Instance Connect enabled on bastion (for emergency access)

---

## Step 1 — Verify the correct key is on the bastion

Connect via AWS Console → EC2 → bastion → **Connect → EC2 Instance Connect**.

Check what public key is loaded:

```bash
cat ~/.ssh/authorized_keys
```

---

## Step 2 — Verify your local .pem matches

Run this locally in PowerShell:

```powershell
ssh-keygen -y -f "C:\Users\<you>\path\to\your-key.pem"
```

The output (public key starting with `ssh-rsa AAAA...`) must match what's in `authorized_keys` on the bastion.

---

## Step 3 — If keys don't match, fix it

If the public keys differ, replace `authorized_keys` on the bastion with your local key's public key.

On the bastion (via EC2 Instance Connect):

```bash
echo "ssh-rsa AAAAB3NzaC1yc2E..." > ~/.ssh/authorized_keys
```

Paste the full output from Step 2 above.

Verify:

```bash
cat ~/.ssh/authorized_keys
```

---

## Step 4 — Open the SSH tunnel

Run in **PowerShell** (not MINGW/Git Bash — Windows doesn't respect `chmod` in MINGW):

```powershell
ssh -i "C:\Users\<you>\path\to\your-key.pem" `
  -L 8080:<jenkins-private-ip>:8080 `
  ubuntu@<bastion-public-ip> `
  -N
```

**Example (pipeline-studio):**

```powershell
ssh -i "C:\Users\shubh\Pipeline Studio\terraform\environments\dev\pipeline-studio-prod-jump-key.pem" -L 8080:10.0.11.114:8080 ubuntu@44.198.122.181 -N
```

If the command **hangs with no output — that's success**. The tunnel is open.

---

## Step 5 — Access Jenkins

Open your browser:

```
http://localhost:8080
```

Jenkins UI loads via the tunnel.

---

## Why PowerShell and not Git Bash / MINGW?

`chmod 400 key.pem` in MINGW is a no-op on Windows NTFS. OpenSSH on Windows reads actual Windows ACLs, not Unix permissions. Git Bash fakes the `chmod` but doesn't actually change the ACL — so OpenSSH still sees the key as "too open" or fails to use it.

PowerShell uses the Windows-native SSH binary which works correctly with NTFS file permissions.

To fix permissions explicitly in PowerShell if needed:

```powershell
$key = "C:\Users\shubh\Pipeline Studio\terraform\environments\dev\pipeline-studio-prod-jump-key.pem"
icacls $key /inheritance:r
icacls $key /grant:r "$($env:USERNAME):(R)"
icacls $key /remove "NT AUTHORITY\Authenticated Users"
icacls $key /remove "BUILTIN\Users"
```

---

## Security Group Requirements

| Resource | Rule |
|---|---|
| Bastion SG | Inbound port 22 from your IP |
| Jenkins SG | Inbound port 8080 from Bastion SG ID |

Never open Jenkins port 8080 to `0.0.0.0/0`.

---

## Troubleshooting

### Permission denied (publickey)
- Keys don't match → follow Step 2 and 3
- Running in MINGW → switch to PowerShell
- Wrong username → Ubuntu AMIs use `ubuntu`, Amazon Linux uses `ec2-user`

### Tunnel connects but browser times out
- Jenkins SG doesn't allow 8080 from bastion SG
- Jenkins service not running: `sudo systemctl status jenkins`

### Find correct username for your AMI
```bash
aws ec2 describe-instances \
  --filters "Name=ip-address,Values=<bastion-public-ip>" \
  --query 'Reservations[*].Instances[*].Platform'
```
- No output / blank = Linux → try `ubuntu`, then `ec2-user`

### Check key pair attached to instance
```bash
aws ec2 describe-instances \
  --filters "Name=ip-address,Values=<bastion-public-ip>" \
  --query 'Reservations[*].Instances[*].KeyName'
```

---

## Quick Reference

```
# Open tunnel (PowerShell)
ssh -i "path\to\key.pem" -L 8080:<jenkins-private-ip>:8080 ubuntu@<bastion-public-ip> -N

# Access Jenkins
http://localhost:8080

# Verify key match (PowerShell)
ssh-keygen -y -f "path\to\key.pem"

# Fix authorized_keys on bastion (EC2 Instance Connect)
echo "ssh-rsa AAAA..." > ~/.ssh/authorized_keys
```