Fairly detailed logging is done to syslog to the daemon facility at the debug level. As a first troubleshooting step, make sure your syslog configuration logs these messages.

`killall -USR1 sni_proxy` will cause a `/tmp/sni-proxy-connections-*` file to be written listing the current connection states.

For further troubleshooting strace and tcpdump are very useful. To troubleshoot a standard configuration proxying incomming HTTPS connections to backend servers also on port 443, I would recommend:

    # tcpdump -n -p -s0 -w https_traffic.pcap tcp dst port 443 &
    # strace -o sni_proxy.trace ./sni_proxy -f -c /path/to/config.cfg

Just long enough to reproduce the issue, then you can correlate the initial packets of each TCP session and identify the socket file descriptor for that connection and filter the packet capture and strace output to just the affected connection.
