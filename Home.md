https://labs.portcullis.co.uk/tools/enum4linux/
enum4linux -a IP

**nMap Port Scan:**
nmap -sV -O --reason IP
nmap -T4 -sV -V --reason IP

**FTP Enum**
nmap -sV -Pn -vv -p PORTNO --script=ftp-anon,ftp-bounce,ftp-libopie,ftp-proftpd-backdoor,ftp-vsftpd-backdoor,ftp-vuln-cve2010-4221 IP

**MsSQL Enum**
nmap -sV -Pn -p PORTNO --script=ms-sql-info,ms-sql-config,ms-sql-dump-hashes --script-args=mssql.instance-port=1433,smsql.username-sa,mssql.password-sa IP

**SMTP Enum**
nmap -sV -Pn -p PORTNO --script=smtp-commands,smtp-enum-users,smtp-vuln-cve2010-4344,smtp-vuln-cve2011-1720,smtp-vuln-cve2011-1764 IP

**SMB Enum**
nmap --script=smb-enum-shares.nse,smb-ls.nse,smb-enum-users.nse,smb-mbenum.nse,smb-os-discovery.nse,smb-security-mode.nse,smb-vuln-cve2009-3103.nse,smb-vuln-ms06-025.nse,smb-vuln-ms07-029.nse,smb-vuln-ms08-067.nse,smb-vuln-ms10-054.nse,smb-vuln-ms10-061.nse,smb-vuln-regsvc-dos.nse,smb-protocols.nse IP

**SMB CLIENT**
smbclient //IP/Directory

**Nikto **
nikto - host IP -port 80,443

**DIRB**
dirb http://IP/ /usr/share/wordlists/dirb/common.txt 

**Get HTTP HEADER**
curl -I http://IP

**Nmap HTTP Scan**
nmap -sV -Pn -vv -p PORTNO. --script=http-vhosts,http-userdir-enum,http-apache-negotiation,http-backup-finder,http-config-backup,http-default-accounts,http-methods,http-method-tamper,http-passwd,http-robots.txt,http-devframework,http-enum,http-frontpage-login,http-git,http-iis-webdav-vuln,http-php-version,http-robots.txt,http-shellshock,http-vuln-cve2015-1635 IP

