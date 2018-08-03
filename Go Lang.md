# Go Lang
## Installation
### Linux(Debian & Ubuntu)
Linux need define $GOPATH by yourself
```bash
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```
### Go 1.8
For Go 1.8, the default installation path is not including /usr/bin or /usr/local/bin, the whole
package is installed in '/usr/lib/go-1.8/'. Besides, the GOROOT variable is not defined in system
environment variables. You need to do it by yourself. Add the following line in your ~/.bashrc
```bash
export GOROOT=/usr/bin/go-1.8
```
