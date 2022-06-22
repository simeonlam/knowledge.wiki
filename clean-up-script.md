
### ios clean up script
```
#!/bin/bash

cd ~/script

dataPath=~/Library/Developer/Xcode/DerivedData
archivePath=~/Library/Developer/Xcode/Archives

# delete file when create time > 24 hour
find $dataPath -type f -ctime +1 -delete
find $archivePath -type f -ctime +1 -delete

```

### android clean up script
```
```