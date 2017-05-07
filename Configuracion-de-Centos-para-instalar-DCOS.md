instalar NTPD en centOS y levantar ese servicio
vi /etc/sysconfig/network-scripts/ifcfg-ens33 ONBOOT=yes
sudo systemctl restart network
sudo systemctl stop firewalld && sudo systemctl disable firewalld
visudo -f /etc/sudoers #%whell 
vi /etc/selinux/config SELINUX=disabled
sudo yum upgrade --assumeyes --tolerant
sudo yum update --assumeyes

sudo tee /etc/modules-load.d/overlay.conf <<-'EOF'
overlay
EOF

sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

sudo mkdir -p /etc/systemd/system/docker.service.d && sudo tee /etc/systemd/system/docker.service.d/override.conf <<- EOF
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd --storage-driver=overlay
EOF

sudo yum install -y docker-engine-1.13.1 docker-engine-selinux-1.13.1
sudo systemctl start docker && sudo systemctl enable docker

sudo yum install chrony -y
systemctl enable chronyd && systemctl start chronyd
timedatectl set-ntp 1

yum install yum-plugin-versionlock -y
yum versionlock docker-engine-1.13.1 && yum versionlock docker-engine-selinux-1.13.1

generar una llave de ssh-keygen

ssh-copy-id -i ~/.ssh/id_rsa.pub root@ip
