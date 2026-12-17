# Como os quadros acham o caminho dentro da rede local

Lembre 1 byte = 8 bits  
Dentro da rede local, quem manda é o endereço MAC: 48 bits gravados na placa (os 3 primeiros bytes identificam o fabricante). O switch aprende sozinho onde cada MAC mora: ao receber um quadro, ele anota "esse MAC de origem está nesta porta" na tabela CAM. Quando chega um quadro para um MAC conhecido ele entrega só naquela porta; para MAC desconhecido ou broadcast (ff:ff:ff:ff:ff:ff), ele inunda todas as portas (famoso flooding).

1. Numa rede com switch você não enxerga o tráfego dos outros (diferente do hub antigo).  
2. A tabela CAM tem tamanho finito: um ataque de MAC flooding enche a tabela com MACs falsos e força o switch a inundar tudo, virando um hub; essa é a hora que o atacante fareja a rede inteira.

Esse é o motivo de você nao conseguir capturar o tráfego de alguem só ligando o Wireshark. Para ver tudo, SPAN/TAP ou ataque de flooding.  
SPAN/TAP &rarr; espelhamento de porta via software no switch / hardware dedicado no enlace físico

![alt text](Imagens/image.png)

## Olhar do defensor

MAC flooding e ARP spoofing são os dois clássicos de camada 2. Defesas: port security (limite de MACs por porta), DHCP snooping e Dynamic ARP Inspection nos switches gerenciáveis.
