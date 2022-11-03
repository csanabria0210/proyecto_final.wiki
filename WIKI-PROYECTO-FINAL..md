Metodología:

![WhatsApp Image 2022-11-02 at 8 50 05 PM-2](https://user-images.githubusercontent.com/72806691/199634085-bb29fb2d-c3d1-4fd6-90e4-3f4ba151ee74.jpeg)


Se puede observar que en cada cluster, se encuentra una red diferente, que, permite mediante diferentes procesos y procedimientos llegar a los resultados requeridos para el proyecto


![WhatsApp Image 2022-11-02 at 8 50 05 PM](https://user-images.githubusercontent.com/72806691/199634380-40448d74-f472-4e2b-8bb1-754baa1abdbc.jpeg)


Para la red campus, se realizaron los procesos de: subneteo,configuracion DHCP, sub-interfaces, y protocolo PVRST(per vlan rapid spanning tree). Y adicionalmente se utilizo el debido cableado estructurado.
para cada subred se utilizaron los siguientes comandos:

-configure terminal

-interface f0/0.10           //crea la interfaz 10 en el interfaz f0/0 generalmente se pone el número de la VLAN. 
                       
-encapsulation dot1q 10      // se asigna la VLAN 10 a este subinterface.

-ip address 172.17.20.1 255.255.255.0  //Se asigna IP y máscara a este subinterface.

-interface f0/0.30

-encapsulation dot1q 30

-ip address 172.17.30.1 255.255.255.0

-interface f0/0

-no shutdown

-end

![WhatsApp Image 2022-11-02 at 9 07 41 PM](https://user-images.githubusercontent.com/72806691/199635677-54b04662-2cf2-444a-824e-9a9cc2bdb9ca.jpeg)
