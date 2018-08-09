# Go Lang
## Installation
### Linux(Debian & Ubuntu)
Linux need define $GOPATH by yourself
```bash
export GOPATH=$HOME/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```
### Go 1.8
For Go 1.8, the default installation path is not including /usr/bin or /usr/local/bin, the whole package is installed in '/usr/lib/go-1.8/'. Besides, the GOROOT variable is not defined in system environment variables. You need to do it by yourself. Add the following line in your ~/.bashrc
```bash
export GOROOT=/usr/bin/go-1.8
```
### godef tool
For godef tool, it cannot work on source code file encoded in UTF-8 BOM format, the BOM will cause the parser inside godef failed. So, convert all of the source code files to UTF-8 format without BOM can avoid such problem.
Another thing for godef tool is it requires GOPATH to be set properly. And 'go.gopath' option in Vscode setting can affect this. Please make sure it is unset in Vscode.
