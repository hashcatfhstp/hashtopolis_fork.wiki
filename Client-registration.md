**Note**: If the transmission shall be secured with HTTPS, the certificate generated on the server must be imported into the trust store of the client before the client registration to prevent a cert error.  

With the self-signed certificate the following commands must be executed on the client:

`apt install ca-certificates `  
`cp selfsigned.crt /usr/share/ca-certificates/`   
`dpkg-reconfigure ca-certificates` (checkmark new cert)

To register a new agent to the Hashtopolis Server, you first need to create a voucher in the Server-Dashboard (Agents -> New Agent -> New Voucher).  
This can be set by just using the provided random string, or you can enter a custom string. This Voucher then has to be entered when the client is asking for it on the first startup.

On the server config you can set if vouchers can be used multiple times or should be deleted automatically after one registration.