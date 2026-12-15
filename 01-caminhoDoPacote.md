# O caminho de um acesso a um

Quando você digita um endereço e aperta Enter, uma fila de protocolos entra em ação antes do primeiro byte da página: o DNS traduz o nome para IP, sua máquina decide a rota (quase sempre: manda para o gateway), o TCP abre a conexão com o three-way handshake, o TLS negocia criptografia e só então o HTTP pede a página.  
A ferramenta que separa essas etapas é o `curl`.  

## Pontos-chave

- Ordem do acesso:
    1. DNS
    2. Rota/Gateway
    3. TCP (SYN, SYN-ACK, ACK)
    4. TLS
    5. HTTP
- Cada etapa tem um sintoma próprio; diagnosticar é descobrir em qual elo quebrou.
- `curl -w` separa os tempos: namelookup, connect, appconnect(TLS), starttransfer (TTFB).
- TTL no ping/DNS não é "velocidade": é contador de saltos (IP) ou tempo de cache (DNS).

### Comandos que podem vir a ser necessários

`dig +short exemplo.com` &rarr; Resolve o nome e mostra só o IP.  
`curl -I https://exemplo.com` &rarr; Só o cabeçalho HTTP, sem baixar a página.  
`ss -tnp` &rarr; Conexões TCP abertas na sua máquina, com processo.  
`traceroute exemplo.com` &rarr; O caminho salto a salto até o destino.  
`curl -o /dev/null -s -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer}\n' https://exemplo.com` &rarr; Tempos de cada etapa do acesso.

## Camadas e encapsulamento

O modelo Osi tem 7 camadas (_AASTREF_)

- 7 **A**plicação  
- 6 **A**presentação  
- 5 **S**essão  
- 4 **T**ransporte  
- 3 **R**edes  
- 2 **E**nlace  
- 1 **F**ísico  

Já o modelo TCP/IP tem 4 camadas (_ATRE_) que estão dentro das 7 na camada OSI:

- **A**plicação (HTTP, DNS, SSH)
- **T**ransporte (TCP/ UDP)
- **R**ede (IP)
- **E**nlace (ETHERNET/WI-FI)

Cada camada só conversa com a mesma camada do outro lado e entrega o apcote para a de baixo embrulhando com seu cabeçalho (encapsulamento). Seu HTTP vira segmento TCP, que vira pacote IP, que vira quadro Ethernet, que vira sinal no cabo ou no ar.

Cada camada tem seu endereço

- Enlace &rarr; MAC (_local_)
- Rede &rarr; IP (_vale de ponta a ponta_)
- Transporte &rarr; Porta (_identifica o processo_)

**Obs.:** Quando algo quebra a pergunta é "_em que camada?_"

## Pontos-chave

- TCP/IP prático: enlace &rarr; rede(IP) &rarr; transporte(TCP/UDP) &rarr; aplicação.
- Encapsulamento: cada camada embrulha a de cima com seu próprio cabeçalho
- MAC = endereço local; IP = endereço de ponta a ponta; Porta = Processo.
- Diagnostico bom começa nomeando a camada do problema.

### Comandos que podem vir a ser necessários

`ip link` &rarr; Interfaces e MACs (camada 2)
`ip addr` &rarr; Endereços IP de cada interface (camada 3)  
`ip route` &rarr; Para onde os pavotes vão  
`ss -tlnp` &rarr; Portas TCP escutando (camada 4)  
`curl -v https://exemplo.com` &rarr; Aplicação falando, com bastidores (camada 7)

#### Olhar do defensor

Ataque também tem camada:  

- ARP spoofing é camada 2
- Ip spoofing é 3
- SYN flood é 4
- SQL Injection é 7  

A defesa certa mora na mesma camada do ataque, logo, um firewall de rede não para um SQL Injection.