# Lab 4: Samba 4 Active Directory and NFS

**Environment:** Debian 13 servers and a Windows 11 workstation in VMware Workstation, NAT network `192.168.124.0/24`

## Contents
1. [Theory](#1-theory)
2. [Samba 4 domain controller (Debian)](#2-samba-4-domain-controller-debian)
3. [Windows workstation and users](#3-windows-workstation-and-users)
4. [NFS and the SMB share](#4-nfs-and-the-smb-share)
5. [Problems and fixes](#5-problems-and-fixes)

---

## 1. Theory

### Active Directory
Active Directory (AD) is Microsoft's directory service. Active Directory Domain
Services (AD DS) stores objects such as groups, users, computers, printers and
policies in one central database, and lets every computer in the domain
authenticate against it. It uses **LDAP** for the directory, **Kerberos** for
authentication and **DNS** for locating servers. In simple words, AD is a panel
from which an administrator can add, remove, give access to and control objects
from one place.

In networks with many computers it gives single sign-on (one account works on
every domain machine), central creation and removal of users and computers,
organisation in Organizational Units, and Group Policy to apply settings to many
machines at once. Permissions are given to groups, so adding a user to a group
grants all the access at once.

### Domain controller
A domain controller (DC) is a server that runs AD DS. It holds a copy of the
directory and authenticates users and computers (Kerberos), and answers directory
queries (LDAP).

A workstation finds the DC through **DNS**. It uses the DC as its DNS server and
asks for the domain's SRV records, such as `_ldap._tcp.dc._msdcs.gsr.ipb.local`
and `_kerberos._tcp.gsr.ipb.local`. DNS answers with the name and port of the
controller, and an A record gives its address. That is why the workstation's DNS
must point to the DC.

### SMB and Samba
SMB is a network protocol for sharing files and printers. Samba is the free
implementation of it for Linux, and works as a translator between Linux and
Windows. **Samba 4** can act as an Active Directory domain controller, with its
own LDAP directory, Kerberos and DNS (internal or BIND9).

### NFS and the suid risk
NFS (Network File System) is a distributed file system protocol that lets a
client computer access files over a network. A company could, for example, give
users access to specific folders by position and working group.

**Why suid is a concern.** A file with the suid bit runs with the privileges of
its owner. On an NFS share, the root user of a client can create a file, make it
owned by root and set the suid bit. If a normal user on the server then runs that
file, it runs as root, so the attacker gets root on the server. The server cannot
trust the client's root, because the attacker controls the client.

**Measures:**
- Keep `root_squash` (the default), which maps the client's root to `nobody`.
  Never use `no_root_squash` on writable shares.
- Mount with `nosuid` (and `noexec`) so the suid bit is ignored.
- Export only to specific hosts, as in this lab, where only the DC is allowed.
- Use `ro` when writing is not needed.

---

## 2. Samba 4 domain controller (Debian)

I created a Debian VM and renamed it `gsr-dc`. The network was configured
automatically through DHCP, but a static address is required: `192.168.124.150`.

    hostnamectl set-hostname gsr-dc

![Hostname and static address](screenshots/01-hostname-ip.png)

### Install Samba 4
    apt install samba winbind smbclient krb5-user krb5-config dnsutils

I added a few more packages for later needs (Kerberos tools and DNS tools).

![Installing Samba](screenshots/02-install-samba.png)

### Switch services
The standalone services are disabled and the AD service is enabled:

    systemctl disable --now smbd nmbd winbind
    systemctl unmask samba-ad-dc
    systemctl enable samba-ad-dc

![Services](screenshots/03-services.png)

### Provision the domain
This is one of the most important steps. The parameters are: realm
`gsr.ipb.local`, domain `gsr`, server role `dc`, DNS backend `SAMBA_INTERNAL` and
the DNS forwarder `192.168.124.2`. The forwarder is set with `--option` because
this version of `samba-tool` has no `--dns-forwarder` flag.

    mv /etc/samba/smb.conf /etc/samba/smb.conf.orig
    samba-tool domain provision \
      --use-rfc2307 --realm=GSR.IPB.LOCAL --domain=GSR \
      --server-role=dc --dns-backend=SAMBA_INTERNAL \
      --option="dns forwarder = 192.168.124.2"
    cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
    systemctl start samba-ad-dc

![Provisioning](screenshots/04-provision.png)

### Use its own DNS
The DC uses its own DNS server:

    search gsr.ipb.local
    nameserver 192.168.124.150

### Check
    systemctl status samba-ad-dc
    host -t SRV _ldap._tcp.gsr.ipb.local
    kinit administrator@GSR.IPB.LOCAL
    klist

The service is `active (running)`, the SRV record is answered and `klist` shows
a Kerberos ticket.

![Service running and SRV record](screenshots/05-check-srv.png)
![Kerberos ticket](screenshots/06-klist.png)

---

## 3. Windows workstation and users

For the workstation I used Windows 11. Choose an edition other than Home,
because Home cannot join a domain.

1. **Rename the PC** (Settings → System → About) to `gsr-ws-01`.
2. **Set the DNS server.** Find the adapter with `ipconfig /all`, open its
   properties → IPv4 → *Use the following DNS server* and enter the DC's address
   `192.168.124.150`. Check with `nslookup` using the domain name.

![Rename and DNS](screenshots/07-ws-rename-dns.png)
![nslookup](screenshots/08-nslookup.png)

3. **Join the domain.** Settings → Accounts → Access work or school → Connect →
   *Join this device to a local Active Directory domain* → `gsr.ipb.local`. Log
   in with the administrator credentials and restart.

![Join the domain](screenshots/09-join-domain.png)

4. **Log in** as `GSR\Administrator`. The sign-in screen shows the domain name.
5. **Install RSAT.** Settings → System → Optional features → View features →
   search `RSAT`. Of the several options, choose **RSAT: Active Directory Domain
   Services and Lightweight Directory Services Tools**.

![RSAT installation](screenshots/10-rsat.png)

6. **Active Directory Users and Computers.** After the installation the
   application appears in the Start menu. The domain `gsr.ipb.local` is shown
   with its users, computers and so on, which confirms management access.

![ADUC with the domain](screenshots/11-aduc.png)

7. **Create the group and users.** Group `GSR Users`, one user per student, and
   each user added to the group through the **Member Of** tab. New users join
   **Domain Users** by default.

![Group and users](screenshots/12-group-users.png)
![Member Of tab](screenshots/13-member-of.png)

8. **Log in as each user.** Both domain users can sign in on the workstation.

![First user logged in](screenshots/14-login-user1.png)
![Second user logged in](screenshots/15-login-user2.png)

---

## 4. NFS and the SMB share

### NFS server
I cloned the Debian VM, giving the clone a different address, `192.168.124.180`,
and its own hostname. I created `/home/backup`, installed `nfs-kernel-server` and
shared the directory read/write **only** to the DC in `/etc/exports`:

    mkdir -p /home/backup
    apt install nfs-kernel-server
    echo "/home/backup 192.168.124.150(rw,sync,no_subtree_check)" > /etc/exports
    exportfs -ra
    exportfs -v

![NFS server address and directory](screenshots/16-nfs-ip.png)
![/etc/exports and exportfs -v](screenshots/17-exports.png)

### Read-only SMB share on gsr-dc
On the DC I created `/mnt/gsr` and added a section at the end of
`/etc/samba/smb.conf`:

    [gsr]
        path = /mnt/gsr
        read only = yes

![/mnt/gsr and smb.conf](screenshots/18-smb-conf.png)

From the workstation, both domain users could open `\\gsr-dc\gsr` and read its
contents, but creating a file failed because the share is read only. This shows
that the share is accessible to all domain users.

![Share opened by a domain user](screenshots/19-share-open.png)
![Creating a file is denied](screenshots/20-share-readonly.png)

### Mount the NFS share at boot
On gsr-dc I installed `nfs-common`, created `/mnt/backup` and added this line to
`/etc/fstab`:

    192.168.124.180:/home/backup  /mnt/backup  nfs  defaults,_netdev,nofail  0  0

I tested it with `mount -a`, and `df -h /mnt/backup` showed the share from the NFS
server mounted. A test file created on gsr-dc appeared in `/home/backup` on the
NFS server, which proves that read and write works. After a reboot of gsr-dc the
share was mounted automatically, so the mount at boot works. The `_netdev`
option makes the system wait for the network before mounting, and `nofail` stops
the boot from hanging if the NFS server is off.

![fstab line](screenshots/21-fstab.png)
![df -h after mount -a](screenshots/22-df-mount.png)
![df -h after reboot](screenshots/23-df-reboot.png)

---

## 5. Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| `--dns-forwarder` was not recognised | Not an option of `provision` in this version | `--option="dns forwarder = 192.168.124.150"` style option |
| `samba-ad-dc` was skipped at start | Provisioning had not completed | Provision again, then start the service |
| Windows could not find the domain | Its DNS was not the DC | Set the DNS to the DC's address only |
| ADUC showed a red X and no domain | PC not joined, or not logged in as a domain user | Join the domain and sign in as `GSR\Administrator` |
| NFS `access denied by server` | Export empty, or client address not the allowed one | Fix `/etc/exports`, then `exportfs -ra` |
| `/mnt/backup` did not exist | Mount point missing | `mkdir -p /mnt/backup` |

## What I learned
- A workstation finds the domain controller through DNS SRV records, so the DC
  must be its DNS server.
- NFS access is controlled by the client address in `/etc/exports`, and
  `root_squash` protects the server from a client's root.
- `_netdev` and `nofail` make network mounts safe at boot.
