```
https://www.youtube.com/watch?v=Se7JtzFVZGE
```

#### Jenkins Install

```
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```

```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

#### Login to jenkins and manage nodes

#### Slave Machine 

```
mkdir opt
cd opt
mkdir jenkins
pwd
```

#### Add as an remote root directory in jenkins master
```
/home/ubuntu/opt/jenkins
```

#### Select Launch Methos as SSH

#### On Slave Machine 

```
ssh-keygen
```

#### Create an ssh key 

```
~/.ssh
```
```
ls
authorized_keys  id_ed25519  id_ed25519.pub
```

```
hostname -i
```
10.0.11.114

#### Add Host name to Jenkins Master Host (root)

#### Add Private key in jenkin Master

#### Create an node add private key jenkins master carefully


### 