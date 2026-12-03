# Homelab – DevOps tanulólabor

## Környezet

```
Laptop (HP EliteBook 745 G6, Windows, 16 GB RAM)
  └─ VMware Workstation
       └─ Proxmox VE (192.168.248.129) – 8 GB RAM, 4 mag
            └─ devbox VM (192.168.248.50) – Ubuntu 24.04, 4 GB RAM
                 ├─ git, ansible, docker
                 └─ ~/homelab  ->  github.com/Dmogyorosi/homelab
```

## 1. Nested virtualizáció (VMware)
VM Settings -> Processors -> Virtualize Intel VT-x/EPT or AMD-V/RVI

```bash
ls /dev/kvm
egrep -c '(vmx|svm)' /proc/cpuinfo
```

## 2. SSH-kulcs a devboxhoz (laptop, PowerShell)
```powershell
ssh-keygen -t ed25519 -C "devops-lab" -f "$env:USERPROFILE\.ssh\lab_ed25519"
scp "$env:USERPROFILE\.ssh\lab_ed25519.pub" root@192.168.248.129:/root/lab_key.pub
```

## 3. Devbox VM létrehozása cloud-inittel (Proxmox)
```bash
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
qm create 100 --name devbox --memory 4096 --cores 4 --cpu host \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single \
  --ostype l26 --agent enabled=1 --serial0 socket --vga serial0
qm set 100 --scsi0 local-lvm:0,import-from=/root/noble-server-cloudimg-amd64.img,discard=on
qm set 100 --ide2 local-lvm:cloudinit --boot order=scsi0
qm set 100 --ciuser devops --sshkeys /root/lab_key.pub \
  --ipconfig0 ip=192.168.248.50/24,gw=192.168.248.2 --nameserver 1.1.1.1
qm resize 100 scsi0 12G
qm set 100 --onboot 1
qm start 100
```

## 4. Belépés és eszközök (devbox)
```bash
ssh -i "$env:USERPROFILE\.ssh\lab_ed25519" devops@192.168.248.50
cloud-init status
sudo apt update
sudo apt install -y qemu-guest-agent git ansible
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker devops
docker run --rm hello-world
```

## 5. Óra-szinkron (alvó mód után)
```bash
# Proxmox
date -s "YYYY-MM-DD HH:MM:SS"
hwclock --systohc
systemctl restart chrony
# devbox
sudo systemctl restart systemd-timesyncd
```

## 6. Git + GitHub (devops userrel, sudo nélkül)
```bash
git config --global user.name "Solaris"
git config --global user.email "93130650+Dmogyorosi@users.noreply.github.com"
git config --global init.defaultBranch main
ssh-keygen -t ed25519 -C "devbox-github" -f ~/.ssh/id_ed25519
ssh -T git@github.com
git init
git add README.md
git commit -m "Első commit"
git remote add origin git@github.com:Dmogyorosi/homelab.git
git push -u origin main
```

## Hibák és megoldások
| Hiba | Ok | Megoldás |
|---|---|---|
| Nincs /dev/kvm | Nested virt. kikapcsolva | VT-x a VMware-ben |
| scp: No such file | PowerShell nem érti a ~ jelet | $env:USERPROFILE |
| Could not get lock | cloud-init még frissített | cloud-init status --wait |
| Release file not valid yet | Alvó mód után késett az óra | Óra-szinkron |
| Connection timed out | Devbox nem indult el | qm start 100, onboot 1 |
| Permission denied (publickey) | Kulcs root-ként készült | Új kulcs devops-ként |
| unable to auto-detect email | git config nem a devops userhez tartozott | git config devops-ként |

## Megtanult fogalmak
- Virtualizáció: hipervizor, nested virt., KVM, bridge, NAT
- Cloud-init: cattle, not pets
- SSH: kulcspár, authorized_keys, known_hosts
- Linux: sudo vs root, csoportok, systemd, időszinkron
- Docker: docker csoport = root-egyenértékű jog
- Git: config, init, add, commit, push, branch, amend
