## Issue
https://subnet.min.io/issues/7208

## Workaround
1. Assuming minio is already installed, start minio in background
```
export GOROOT=/usr/local/go 
export PATH=$GOROOT/bin:$PATH 
alias minio=$HOME/go/bin/minio
nohup $HOME/go/bin/minio server --address :9000 --console-address :9090 $HOME/data &
```

2. Set alias
```
mc alias set minio-allan http://localhost:9000 minioadmin minioadmin
```

3. Install apache
```
sudo apt-get install apache2 apache2-utils
```

4. Run mc trace
```
nohup mc admin trace -a myminio | sudo /usr/bin/rotatelogs /var/log/minio.trace 1K &
```

5. Observe logs being created every ~1K. No large logs are untruncatable
<img width="544" alt="image" src="https://user-images.githubusercontent.com/16472240/211939788-52d2c34c-0bae-4b0a-8b52-a212ac311e12.png">
