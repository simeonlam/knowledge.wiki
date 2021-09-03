# Tools

1.8.5 argocd
```
VERSION=v1.8.5
curl -sSL -o /usr/local/bin/argocd-$VERSION https://github.com/argoproj/argo-cd/releases/download/$VERSION/argocd-darwin-amd64
chmod +x /usr/local/bin/argocd-$VERSION
ln -s /usr/local/bin/argocd-$VERSION /usr/local/bin/argocd
```