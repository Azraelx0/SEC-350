# Midterm Prep
### Will include firewall configs, practice web server setup, and passwordless setup

### fw01 config

```
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Wazuh agent communications with Wazuh server'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'
set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to jump'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ member interface 'eth2'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN member interface 'eth1'
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone WAN member interface 'eth0'
set interfaces ethernet eth0 address '10.0.17.120/24'
set interfaces ethernet eth0 description 'SEC350-02-WAN'
set interfaces ethernet eth0 hw-id 'bc:24:11:8a:af:44'
set interfaces ethernet eth0 offload gro
set interfaces ethernet eth0 offload gso
set interfaces ethernet eth0 offload sg
set interfaces ethernet eth0 offload tso
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth1 description 'azrael-LAN'
set interfaces ethernet eth1 hw-id 'bc:24:11:af:34:e1'
set interfaces ethernet eth2 address '172.16.50.2/29'
set interfaces ethernet eth2 description 'azrael-DMZ'
set interfaces ethernet eth2 hw-id 'bc:24:11:77:48:5e'
set interfaces loopback lo
set nat destination rule 10 description 'HTTP->web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'SSH->JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 11 description 'NAT FROM LAN to WAN'
set nat source rule 11 outbound-interface name 'eth0'
set nat source rule 11 source address '172.16.150.0/24'
set nat source rule 11 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth1
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set service ssh listen-address '172.16.150.2'
set service ssh port '22'
set system host-name 'fw01-azrael'
```

### Nginx web server on jump
- First temp rule to allow internet access
  - set firewall ipv4 name DMZ-to-WAN rule 999 action accept
  - set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.4
  - set firewall ipv4 name DMZ-to-WAN rule 999 description "TEMP - Allow jump to download packages"
  - commit -> save
  - delete when done
- now sudo apt install nginx
- change default index.html file
- now allow port 80 from mgmt01 to jump
set firewall ipv4 name LAN-to-DMZ rule 15 action accept
set firewall ipv4 name LAN-to-DMZ rule 15 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 15 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 15 destination port 80
commit
save

### Passwordless login
- On win machine
  - ssh-keygen -t rsa -b 4096
- verify key
  - type C:\Users\azrael\.ssh\id_rsa.pub
- may need to add temp rule on fw between dmz and lan 
set firewall ipv4 name LAN-to-DMZ rule 999 action accept
set firewall ipv4 name LAN-to-DMZ rule 999 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 999 source address 172.16.150.50
set firewall ipv4 name LAN-to-DMZ rule 999 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 999 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 999 description "TEMP - SSH from wks01 to jump"
commit
save
(delete when done)
- Now copy to linux machine
  - scp C:\Users\azrael\.ssh\id_rsa.pub azrael-adm@172.16.50.4:~/ 
- to add key to authorized keys on jump user (cat doesn't work for some reason)
  - sudo tee -a /home/jump-azrael-passless/.ssh/authorized_keys < ~/id_rsa.pub
- may need to change permissions
  - sudo chmod 600 /home/jump-azrael-passless/.ssh/authorized_keys
  - sudo chown jump-azrael-passless:jump-azrael-passless /home/jump-azrael-passless/.ssh/authorized_keys
- now test connection
  - from wks ssh jump-azrael-passless@172.16.50.4
  - it should ask for key passphrase
