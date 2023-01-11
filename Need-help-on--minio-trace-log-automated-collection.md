## Issue
https://subnet.min.io/issues/7208
The proposed workaround with logrotate is flawed as described by https://serverfault.com/questions/221337/logrotate-successful-original-file-goes-back-to-original-size:
```
When logrotate runs, it truncates the original file but "even though you truncate the file, the process writing to the file will continue writing at whichever offset it were at last. So what's happening is that logrotate truncates the file, size is zero, process writes to the file again, continuing at the offset it left off, and you now have a file with NULL-bytes up to the point where you truncated it plus the new entries written to the log."

Therefore the log "go(es) back to the same size it originally was".
```

## Workaround - Setup
1. Assuming minio is already installed, start minio in background
```
export GOROOT=/usr/local/go 
export PATH=$GOROOT/bin:$PATH 
alias minio=$HOME/go/bin/minio
nohup $HOME/go/bin/minio server --address :9000 --console-address :9090 $HOME/data &
```

2. Set alias
```
mc alias set myminio http://localhost:9000 minioadmin minioadmin
```

## Workaround - Logrotate - Fail
1. Create trace file
```
sudo touch /var/log/minio.trace
sudo chown ubuntu /var/log/minio.trace
sudo chgrp ubuntu /var/log/minio.trace
sudo chmod 644 /var/log/minio.trace
```

2. Setup logrotate
```
sudo touch /etc/logrotate.d/minio-client-trace
sudo vi /etc/logrotate.d/minio-client-trace
```

Add text
```
compress
/var/log/minio.trace {
        daily
        dateext
        copytruncate
}
```

3. Restart logrotate
```
sudo service logrotate restart
sudo service logrotate.timer restart
sudo systemctl status logrotate
sudo systemctl status logrotate.timer
```

4. Start trace in background. Ensure sufficient permissions.
```
nohup mc admin trace -a myminio &> /var/log/minio.trace &
```

5. Test logrotate since it only runs once a day by default
```
sudo logrotate -f /etc/logrotate.d/minio-client-trace
```

6. Observe large initial log not truncated
```
ls -ltr /var/log/minio*
```
<img width="531" alt="image" src="https://user-images.githubusercontent.com/16472240/211941552-8eb25ddf-0521-4c54-a866-6f47a4132bb7.png">

## Workaround - Apache rotatelogs - Pass
1. Install apache
```
sudo apt-get install apache2 apache2-utils
```

2. Run mc trace
```
nohup mc admin trace -a myminio | sudo /usr/bin/rotatelogs /var/log/minio.trace 1K &
```

3. Observe logs being created every ~1K. No large logs are untruncatable
<img width="544" alt="image" src="https://user-images.githubusercontent.com/16472240/211939788-52d2c34c-0bae-4b0a-8b52-a212ac311e12.png">
