## VLAN-ok és alhálózatok

| Telephely | VLAN ID | VLAN név | IPv4 alhálózat | Átjáró (IPv4) | IPv6 előtag (Prefix) | Átjáró (IPv6) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| Központ | 10 | Felhasznalok | 10.10.10.0/24 | 10.10.10.1 | 2001:db8:10:10::/64 | 2001:db8:10:10::1 |
| Központ | 20 | Szerverek | 10.10.20.0/24 | 10.10.20.1 | 2001:db8:10:20::/64 | 2001:db8:10:20::1 |

## Eszközök és interfészek címzése

| Telephely | Eszköz | Interfész / VLAN | IPv4-cím / Maszk | IPv6-cím / Prefix | Megjegyzés |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Központ | R1-CORE | Gi0/0.10 | 10.10.10.1/24 | 2001:db8:10:10::1/64 | RoAS / SVI átjáró |
| Központ | R1-CORE | Gi0/0.20 | 10.10.20.1/24 | 2001:db8:10:20::1/64 | Szerver alhálózat |
| Központ | SW1-ACC | VLAN 10 | 10.10.10.2/24 | 2001:db8:10:10::2/64 | Menedzsment |
