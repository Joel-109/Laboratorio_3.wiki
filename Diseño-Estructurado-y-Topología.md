
# ¿Cuántas subredes se necesitan?

- **Intranet BOG:** 4 subredes (4 VLANS)
- **Intranet MAD:** 4 subredes (4 VLANS)

# ¿Cuántas interfaces/hosts requiere la subnet?

## Intranet BOG: 
- VLAN 8 (PC1, PC3 ,R1_BOG) -> 3
- VLAN 16 (PC2,PC4, R1_BOG) -> 3
- VLAN 24 (Server, Printer1, Printer2, R1_BOG) -> 4
- VLAN 99 (R1_BOG, S1_Intranet, S2_Intranet, S3_Intranet) -> 4

## Intranet MAD: 
- VLAN 2 (PC5, PC8 ,R2_ESP) -> 3
- VLAN 4 (PC6,PC7, R2_ESP) -> 3
- VLAN 6 (Printer1, Printer2, R2_ESP) -> 3
- VLAN 99 (R2_ESP, S4_Intranet, S5_Intranet, Multi Layer Switch 0) -> 4

## DMZ
- DNS Server, WEB_Server, Tracker_Server, Router -> 4

## Internet IPv4

## E


How many devices/hosts does a given subnet require? 

What devices/interfaces are part of the subnet? 

Which parts of your network use private addresses and which use public? 

Where should the addresses be conserved? 


# Topología Planteada

![Topología](https://github.com/Joel-109/Laboratorio_3/blob/main/Topologia.png?raw=true)

# Cableado Estructurado


![Cableado Estructurado 1](https://github.com/Joel-109/Laboratorio_3/blob/main/Cableado_Estructurado_1.png)


![Cableado Estructurado 2](https://github.com/Joel-109/Laboratorio_3/blob/main/Cableado_Estructurado_2.png?raw=true)