
# ¿Cuántas subredes se necesitan?

- **Intranet BOG:** 4 subredes (4 VLANS)
- **Intranet MAD:** 4 subredes (4 VLANS)

# ¿Cuántas interfaces/hosts requiere la subnet y que dispositivos son parte de cada subred?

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

## Internet IPv4 & Links
- ISP_BOG - ISP_NET, ISP_BOG - ISP_FL, ISP_NET - ISP_ESP, ISP_NET - IS_FL, ISP_FL - ISP_ESP -> 5
- ISP_ESP - R2_ESP -> 1
- ISP_BOG - R1_BOG -> 1

# ¿Que partes de la red usarán IP's públicas y cuales IP's privadas? 
- DMZ: Todos usan pública
- Intranet BOG: Servidor, Router y VLAN's direcciones públicas, los restantes privadas.
- Intranet MAD: Router, Switch Multicapa y VLAN's direcciones públicas, los restantes Privadas
- Internet: Todas las direcciones deben ser públicas.




# ¿Donde las direcciones deben ser conservadas ?
- En los servidores, routers y VLAN's de toda la topología, el resto debe usar direcciones estáticas.


# Topología Planteada

![Topología](https://github.com/Joel-109/Laboratorio_3/blob/main/Topologia.png?raw=true)

# Cableado Estructurado


![Cableado Estructurado 1](https://github.com/Joel-109/Laboratorio_3/blob/main/Cableado_Estructurado_1.png)


![Cableado Estructurado 2](https://github.com/Joel-109/Laboratorio_3/blob/main/Cableado_Estructurado_2.png?raw=true)


# Configuración Servicios de Asignación Eficiente de Direccionamiento
- Se configuró DHCP Stateless con SLAAC, debido a que no hace falta dar un seguimiento de la asignación de direcciones. De esta manera, se configuró dicho servicio en los routers de ambas redes (Intranet BOG e Intranet MAD)l, para que brindará solamente la dirección del servidor DNS y los hosts pudieran armar su propia dirección IPv6 en base a su dirección MAC y a la IP del mismo router. A continuación se exponen los comandos base realizados para la configuración de este servicio. 


**DHCP STATELESS**
```
ipv6 dhcp pool stateless
 dns-server 2001:1200:FC11:FFF1::3
 domain-name jaan.com
```

**CONFIGURACIÓN SLAAC**
Para configurar SLAAC fue necesario asignar a cada subinterfaz del router la bandera, que permite indicar el tipo de direccionamiento a utilizar. A continuación se expone el comando base que se realizó para cada subinterfaz del router MAD y BOG.
```
interface FastEthernet0/1.X
 encapsulation dot1Q 8
 no ip address
 ipv6 address 2001:1200:FA11:FF08::1/64
 ipv6 nd other-config-flag
 ipv6 dhcp server stateless
```
