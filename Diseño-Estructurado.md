
# ¿Cuántas subredes se necesitan?

- **Intranet BOG:** 4 subredes (4 VLANS)
- **Intranet MAD:** 4 subredes (4 VLANS)

# ¿Cuántas interfaces/hosts requiere la subnet?

- **Intranet BOG:** 
**1.** VLAN 8 (PC1, PC3 ,R1_BOG) -> 3

**2.** VLAN 16 (PC2,PC4, R1_BOG) -> 3

**3.** VLAN 24 (Server, Printer1, Printer2, R1_BOG) -> 4

**4.** VLAN 99 (R1_BOG, S1_Intranet, S2_Intranet, S3_Intranet) 
- **Intranet BOG:** VLAN 8 (3), VLAN 16 (3), VLAN 24 (3), VLAN 99 (4)
- **DMZ:** 4 

How many devices/hosts does a given subnet require? 

What devices/interfaces are part of the subnet? 

Which parts of your network use private addresses and which use public? 

Where should the addresses be conserved? 