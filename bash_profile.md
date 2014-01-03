```
#!/bin/bash 
alias netstat-count=CountSockets
alias netstat-total=TotalSockets
alias netstat-mon=NetStatMon

function CountSockets() {
	netstat -tan | awk '{print $4}'  | sort | uniq -c
}

function TotalSockets() {
	netstat-count
	echo "Total: " | netstat-count | awk '{ sum+=$1 } END {print sum}'
}

function NetStatMon() {
	while true; do netstat-total; sleep $1; done
}
```
