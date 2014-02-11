Problems with asynchronous DNS resolution.

Current (blocking) DNS implementation, as viewed from a single connection:

    accept new connection
    read data from client
    parse handshake
    (assuming wildcard table entry which requires DNS resolution)

    foreach DNS server until response:
        send DNS query
        wait for DNS response

    foreach address in DNS response until successful:
        attempt connection
        wait for TCP handshake

The difficulty is representing these two loop in the connection state machine.
Our current state machine looks like this:

    NEW -> ACCEPTED -> CONNECTED -> CLIENT_CLOSED
              |           |              |
              |           V              V
              \----> SERVER_CLOSED --> CLOSED

In order to track a non blocking connect request, we need to add two states
parsed and connecting. The parsed state is used to indicate we have
successfully parsed the client handshake and extracted the hostname. The
connecting stable indicates we have made a nonblocking connect() call, and are
waiting for the server socket to become writable.

Nonblocking DNS requires an additional state: queried to indicate that a DNS
query has been sent and we are waiting on a reply.

In order to reproduce the full retry logic of the existing blocking DNS and
connection code, we would need to further expand the state machine a list of
remaining servers to try for both the DNS query and the subsequent connect().

Whats further frustrating is in the case that the table entry is not a wild
card table entry, these lists are not required. Would it be reasonable to drop
the retry logic for both DNS servers and the connect() calls? DNS servers
normally rotate the order of addresses in their responses to achieve a load
balancing effect, and many client would give up before the two second connect
timeout.

Another alternative worth mentioning for completeness sake is to query both all
DNS servers is parallel, and/or then attempt connecting to all addresses in the
DNS response in parallel. This is a bad idea: first off it creates a lot of
unnecessary load on the DNS servers and/or backend servers, second it requires
more resources on the server running sniproxy as well, and finally in most
cases it is completely unnecessary since the first server will probably respond
in a timely manner.