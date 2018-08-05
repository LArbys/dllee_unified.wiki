Updating the certificates involves

* copying the new certificates from uboonebuild to a local computer (e.g. nudot or meitner)
* use singularity to build a new xrootd container with these certs in the proper location

The readme at this [repo](https://github.com/LArbys/singularity-xrootd) will have instructions on how to do this.

## When do you know you need this?

You'll see an error like this. Note I have 'xxx' certain portions of the output since it didn't seem safe to have all the detail publically available.  

```
xxx@xxxx:~$ voms-proxy-init -noregen -voms fermilab:/fermilab/uboone/Role=Analysis
Your identity: /DC=org/DC=cilogon/C=US/O=XXXX/OU=People/CN=XXXX/CN=UID:XXXX
Contacting  XXXXXX:15001 [/DC=org/DC=opensciencegrid/O=Open Science Grid/OU=Services/CN=voms2.fnal.gov] "fermilab" Failed

Error: Error during SSL handshake:error:XXXXXXX:lib(XXXX):verify_callback:outdated CRL found, revoking all certs till you get new CRL:sslutils.c:2115
outdated CRL found, revoking all certs till you get new CRL
Function: verify_callback
error:80066411:lib(128): ...
certificate failed verify: ...
Function: verify_callback
error:14090086:SSL routines:ssl3_get_server_certificate:certificate verify failed:s3_clnt.c:1264
certificate verify failed
Function: ssl3_get_server_certificate
```
