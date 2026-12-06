# HyperText Transfer Protocol (HTTP)

- HTTP uses a default port 80 which can be changed.
- `http://user:pass@example.com:80/something.php?login=true#status` - in this the *http://* is the scheme - Next the *user:pass* is the user part - Then *example.com* is the host and with its *80* is the port - After that we have the path *dashboard.php* - At last we have the query string *?login=true* and *#status* the fragment.

### How it works?
1. When the user types a sites name, the browser sends the request to DNS(Domain Name System), which searches for the IP(Internet Protocol) of the site.
2. The DNS sends the IP back to the browser. Before sending the request to DNS our browser first looks up into a file named `/etc/hosts`. The file stores the IP of the sites we have visited. It can be added personally too.
3. After getting the IP, our browser sends a GET request to the server IP for the root `/`. The site by default sends us to the index.html page instead of root.
4. 
