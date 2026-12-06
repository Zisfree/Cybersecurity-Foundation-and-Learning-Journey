# HyperText Transfer Protocol (HTTP)
First site on W3 - info.cern.ch - is a HTTP based site.

___
- HTTP uses a default port 80 which can be changed.
- `http://user:pass@example.com:80/something.php?login=true#status` - in this the *http://* is the scheme - Next the *user:pass* is the user part - Then *example.com* is the host and with its *80* is the port - After that we have the path *dashboard.php* - At last we have the query string *?login=true* and *#status* the fragment.

### How it works?
1. When the user types a sites name, the browser sends the request to DNS(Domain Name System), which searches for the IP(Internet Protocol) of the site.
2. The DNS sends the IP back to the browser. Before sending the request to DNS our browser first looks up into a file named `/etc/hosts`. The file stores the IP of the sites we have visited. It can be added personally too.
3. After getting the IP, our browser sends a GET request to the server IP for the root `/`. The site by default sends us to the index.html page instead of root.

## cURL
- client URL(Uniform Resource Locator) is a command-line tool and library. It works on HTTP and HTTPS and many other protocols.
- It is very good for sending requests to the server.
- Using `curl http://example.com` gives the raw HTML code of the server we are in.
- Using the -O flag we can request the curl to download the code file. Like index.html and save it inside our device.
- Even thought the output is not printed this time the download and the speed all data is still visible. To remove it we use -s(silent) flag to hide/background it.
- We can also use `curl -h` to see the commands available to use.
- 
