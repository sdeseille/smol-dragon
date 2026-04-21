# Installation instructions for smolbsd on dragon q6a sbc

## setting up the system

### Update the system

```bash
sudo rsetup
```

### Setup ssh

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

### Generate ssh key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519

```

### installing vulkan and opencl

```bash
sudo apt update
sudo apt install -y mesa-vulkan-drivers vulkan-tools
sudo apt install mesa-opencl-icd -y
```

## installing NPU drivers

```bash
sudo apt install fastrpc libcdsprpc1 fastrpc-test -y
```

## installing smolbsd prerequisites

```bash
sudo apt install bmake libarchive-tools qemu-system uuid-runtime -y
```

## activating kvm for current user

```bash
sudo usermod -aG kvm $USER
```

## installing smolbsd

```bash
git clone https://github.com/NetBSDfr/smolBSD
cd smolBSD
```

## Create an ssh service with smolbsd

```bash
cat ~/.ssh/id_ed25519.pub >> service/sshd/etc/mykey.pub
bmake SERVICE=sshd build
```

## Start the ssh service

```bash
./startnb.sh -f etc/sshd.conf
```
