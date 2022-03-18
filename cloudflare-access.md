
- [guide](https://developers.cloudflare.com/cloudflare-one/tutorials/kubectl/)

- sample config.yaml
```
url: http://localhost:8080
# tunnel: x-xxxx-xxx-xxxxx-xxxxxx
tunnel: jenkins
credentials-file: /Users/simeon/.cloudflared/xxxxx.json
loglevel: debug
protocol: http2
```

- cmd
```
brew install cloudflared
cloudflared tunnel login
cloudflared --hostname jenkins.mydomain.com --url http://localhost:8080
cloudflared tunnel list
cloudflared tunnel run
```