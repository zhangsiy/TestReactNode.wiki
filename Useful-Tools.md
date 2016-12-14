## Networking

### Ngrok 
* https://ngrok.com
* Opens up network tunnel to expose your localhost (even behind firewall) to public. 
* Allows easy integration development or testing (such as backend for mobile APP) without needing to deploy the server side.
* How does it work?
  * The client agent helps hand-shaking up a agreed tcp tunnel with the ngrok server, to allow the traffic through firewall/VPN.
  * More details:
    * https://github.com/inconshreveable/ngrok/blob/master/docs/DEVELOPMENT.md
    * https://ngrok.com/docs
* ngrok http 64477 -host-header="localhost:64477"


## File Management

### .Net ZipArchive
* Allows creating in memory stream to represent ZIPs of files
  * http://stackoverflow.com/questions/17232414/creating-a-zip-archive-in-memory-using-system-io-compression 