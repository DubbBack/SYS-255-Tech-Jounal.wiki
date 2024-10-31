Joining a Windows domain on linux:
1. To install the realm type: install realmd samba samba-common oddjob oddjob-mkhomedir sssd
2. Confirm /etc/krb5.conf is set correctly - 

[libdefaults]
* default_realm = COLIN.LOCAL
* dns_lookup_realm = true
* dns_lookup_kdc = true
* rdns = false
* ticket_lifetime = 24h
* renew_lifetime = 7d
* forwardable = true

[realms]

COLIN.LOCAL = {
* kdc = ad02-colin.colin.local
* admin_server = ad02-colin.colin.local
* default_domain = colin.local
}

[domain_realm]
* .colin.local = COLIN.LOCAL
* colin.local = COLIN.LOCAL
3. Finally to join the realm enter: realm join --user=colin.woodrow-adm@COLIN.LOCAL colin.local

Installing Apache and configuring firewall ports:
1. Install httpd with: sudo dnf install httpd -y 
2. Start and enable service with:
* sudo systemctl start httpd
* sudo systemctl enable httpd
3. Configure firewall:
* sudo firewall-cmd --permanent --add-service=http
* sudo firewall-cmd --permanent --add-service=https
* sudo firewall-cmd --reload
4. Check httpd status: sudo systemctl status httpd