#!/bin/bash 
```
alias netcount=CountSockets
alias nettotal=TotalSockets
alias netstat-mon=NetStatMon

function CountSockets() {
	netstat -tan | awk '{print $4}'  | sort | uniq -c
}

function TotalSockets() {
	netcount
	echo "Total: " | netcount | awk '{ sum+=$1 } END {print sum}'
}

function NetStatMon() {
	while true; do nettotal; sleep $1; done
}
```
