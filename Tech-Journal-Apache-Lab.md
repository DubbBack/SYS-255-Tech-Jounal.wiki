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
    - COLIN.LOCAL = {
        * kdc = ad02-colin.colin.local
        * admin_server = ad02-colin.colin.local
        * default_domain = colin.local
    }

[domain_realm]
    * .colin.local = COLIN.LOCAL
    * colin.local = COLIN.LOCAL