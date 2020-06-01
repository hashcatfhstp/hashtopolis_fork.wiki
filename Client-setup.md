## Python Client  

The Python Client is currently the recommended client to be using with hashtopolis.
### Standard Client
Usage and requirements of the original standard python client can be found [here](https://github.com/s3inlc/hashtopolis-agent-python).  
**NOTE: Regarding GDPR compliance it is important to know that the standard client stores hashlists and potfiles in its home directory!**


### GDPR-Recommended Client  
Usage and requirements of the original standard python client can be found [here](https://github.com/hashcatfhstp/hashtopolis-agent-python_fork).  
**NOTE: For better transparency and easier removal of data, in this GDPR-focused version of the client, the hashlists were redirected to the /tmp directory and protected against unauthorized access with unix permissions. Furthermore the creation or retrieval of potfiles by the clients is avoided!**  

