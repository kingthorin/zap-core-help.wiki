# Options Local Proxies screen #

The Options Connection screen allows you to configure the addresses and ports on which ZAP accepts incoming connections.


## Local Proxy ##

By default ZAP will listen on one local address and port, and these are the address and port that you must configure your browser to use as a proxy.

### Address ###

The local address which ZAP will use. All of the available addresses are automatically identified.

### Port ###

The port on which ZAP will listen.

### Behind NAT ###

Indicates that the Local Proxy (ZAP) is behind NAT. When selected ZAP will attempt to determine the public IP address, to properly detect and handle requests with the public IP address (for example, to be served by the ZAP API).

**Note:** This option is only supported when ZAP is running in an AWS EC2 instance. ZAP will obtain the public IP address from [AWS EC2 instance's metadata][AWS EC2 instance_s metadata].
ZAP should be started with this option enabled if access to the API, through the public IP address, is required:

> zap.sh -daemon -port 8080 -host 0.0.0.0 -config proxy.behindnat=true

Also, the [API][] needs to be configured to accept external IP addresses (i.e. the IP address from where ZAP is being accessed).

### Remove Unsupported Encodings ###

Allows the proxy to remove unsupported encodings from the "Accept-Encoding" request-header field, so no (unsupported) encoding transformations are done to the response.
This option should be always enabled unless when testing the encoding transformations.
The messages encoded with unsupported encodings will not be correctly scanned (either by passive and active scanners).

### Security Protocols ###

Allows to choose the SSL/TLS versions enabled for incoming connections (for example, from browsers). At least one version must be enabled, versions unsupported by the JRE will be unselected and disabled.
The option SSLv2Hello must be selected in conjunction with at least one SSL/TLS version.
The security options apply to both the main and all of the additional proxies.

## Additional Proxies ##

You can add as many additional addresses and ports for ZAP to listen on as you like.
This can be useful when testing mobile applications - you can proxy the mobile application via a Wi-Fi interface at the same time as using the backend site directly using a browser proxying through ZAP emulating a mobile user agent.

## See also ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Overview</a></td>
   <td>for an overview of the user interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Options dialogs</a></td>
   <td>for details of the other Options dialog screens</td>
  </tr> 
 </tbody>
</table>


[AWS EC2 instance_s metadata]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html#working-with-ip-addresses
[API]: HelpUiDialogsOptionsApi