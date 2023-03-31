## Steps for getting a Cert
1. Goto [servicenow.llnl.gov](https://servicenow.llnl.gov/) and submit a request for getting a SSL certificate
2. This will start the process of getting you a digicert account.  They will then send you emails on what steps need to be completed for getting a cert for your domain.
3. When you're on the Digicert site and filling out their forms, you need to add a SAN for both sdk.testing and psij.testing because those are sub sub domains, rather than sub domains.  The wildcard cert only applies to *.domain, not *.*.domain
4. Do the CSR stuff for generating the server.key file.
5. As one of their steps, they want you prove ownership of domain.  you do that with a TXT entry in your DNS.  you can do that here: https://domains.google.com/.


## Installing the Certs on your Server
1. Once you have the certs downloaded from digicert, you can copy them to the server.
2. sudo vi /etc/nginx/conf.d/default.conf
3. Add the following:
<img width="925" alt="Screen Shot 2023-03-29 at 2 28 44 PM" src="https://user-images.githubusercontent.com/59938691/228671944-3c67b7ab-e934-41b4-97d4-d1e8f22fa235.png">


4. The files listed above should be inside the cert.zip you got from digicert, except for the *.key file which you created in the CSR creation process.
5. sudo systemctl restart nginx

## Testing and debugging your cert:
If your cert has some error or other issue, you can use the following URL:
https://www.digicert.com/help/



## How to Redirect to HTTPS

If you are hosting the website within an EC2, you can utilize an application load balancer (ALB). You can find some documentation here: https://repost.aws/knowledge-center/elb-redirect-http-to-https-using-alb


## Agent Installation
LLNL security team would like us to install agents in order to monitor the server for security issues.  Installation of Nessus is detailed  here:
https://myconfluence.llnl.gov/pages/viewpage.action?spaceKey=CSP&title=Linux+Nessus+Agent#LinuxNessusAgent-NessusAgentInstallation

## Crowdstrike
Also, you will need to install crowdStrike.  You will need a crowdstrike token provided by Paul Ibarra.
Here are the instructions for installing crowdstrike:
https://www.crowdstrike.com/blog/tech-center/install-falcon-sensor-for-linux/
