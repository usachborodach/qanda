# Чем отличается NAT/MASQUERADE/REDIRECT?
- SNAT меняет source IP на явно указанный адрес
- MASQUERADE меняет source IP на IP исходящего интерфейса (автоматически опеределяет). дороже SNAT
- DNAT меняет destination IP:port на указанный адрес
- REDIRECT меняет destination IP:port на localhost
