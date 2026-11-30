# Что такое iptables?
- классический механизм фильтрации и обработки сетевых пакетов на уровне ядра Linux (L3/L4)
- ещё широко используется, но в современных дистрибутивах заменяютт на nftables
- помимо фильтрации умеет NAT, mangle, conntrack, маркировку, redirect, forwarding
- состоит из 5 таблиц: raw, nat, filter, mangle,  security
- и 5 цепочек: PREROUTING, POSTROUTING, INPUT, OUTPUT, FORWARD
- можно создавать пользовательские цепочки
- действия в правилах: ACCEPT, DROP, REJECT, LOG, RETURN, JUMP, SNAT, DNAT, MASQUERADE, REDIRECT, MARK, NOTRACK 
