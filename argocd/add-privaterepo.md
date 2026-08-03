#### Install Argocd cli 

```
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/
```
```
argocd --version
```

#### Create an Public Key on EC2

```
ssh-keygen -t ed25519 -C "argocd-deploy" -f argocd-deploy-key -N ""
```

```
chmod 600 ~/.ssh/argocd-deploy-key
```

#### ADD argocd-deploy-key on an Github ssh key

#### Then login argocd add repo

```
argocd login argocd.pipeline-studio.devcloudzone.store \
  --username admin \
  --password $(kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d) \
  --insecure
```

```
argocd repo add git@github.com:shubhsJadhav95/pipeline-studio.git \
  --ssh-private-key-path ~/.ssh/argocd-deploy-key \
  --insecure-skip-server-verification
```