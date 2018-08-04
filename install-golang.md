Install golang from the website (the one in brew is broken..)

Edit ~/.bash_profile 

```
export GOPATH=/Users/username/go
export PATH=$GOPATH/bin:$PATH
```

Reload profile : source ~/.bash_profile

To get debugging working with visual studio code install delve:
```
go get -u github.com/derekparker/delve/cmd/dlv
```
