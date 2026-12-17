# Mapa das Redes

um Ipv4 são 32 bits escritos em 4 octetos. A máscara (ou o /24 do CIDR) diz onde termina a parte da rede e onde começa a parte do host; num /24, os 3 primeiros octetos são a rede e o último é o host, 256 endereços, dos quais o primeiro é o endereço da rede e o ultimo é o broadcast, sobrando 254 utilizáveis. Quanto maior o número depois da barra, menor a rede:

- /25 &rarr; 126 hosts
- /30 &rarr; 2 hosts (perfeito para enlace entre roteadores)
- /32 &rarr; é um host só

## Nem todo IP é público

**Privado**  

```text
10.0.0.0/8
172.16.0.0/12
182.168.0.0/16
```

Só existem em redes locais, quem traduz para internet é o NAT.

**LOOPBACK**

```text
127.0.0.0/8
```

**link-local** (quando DHCP falha)

```text
168.254.0.0/16
```