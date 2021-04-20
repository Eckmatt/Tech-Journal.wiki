## ADDS

While Configuring AD is fairly streamlined, joining vCenter through AD and using AD to authenticate vCenter can prove tricky.

1. The easiest way I've found to join vCenter to your domain is through the cli. Obviously, make sure your DNS on your VCSA is configured properly beforehand, and that your FQDN on your VCSA and in your DNS records match.
2. Using the cli, use `/opt/likewise/bin/domainjoin-cli join _domain_ _DomainAdmin_ `
3. If everything is working, you should be prompted in type in the password for your Domain Admin account
4. Fully reboot your VCSA
5. Once that is done, login to vSphere and go to Administration -> Single Sign-On -> Configuration -> Identity Sources, and make sure to add your domain name to the list of sources
6. Once that is done, go to the "Users and Groups" section under Single Sign-On and add the users and groups along with their respective vCenter privileges to the list.