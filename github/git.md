#### Generate an key at EC2 Instance
```
ssh-keygen -t ed25519 -C "jenkins@pipeline-studio"
```

#### Display an Public Key 
```
cat ~/.ssh/id_ed25519.pub
```

#### Add Key In Github SSH Key

#### Create Connection at EC2 Instance Run IN EC2

```
ssh -T git@github.com
```
#### Now Create an Git Clone 
```
git clone git@github.com:shubhsJadhav95/pipeline-studio.git
```