# **Metodología**:

![WhatsApp Image 2022-11-02 at 8 50 05 PM-2](https://user-images.githubusercontent.com/72806691/199634085-bb29fb2d-c3d1-4fd6-90e4-3f4ba151ee74.jpeg)

## _**CAMPUS**_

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

Además, para esta topologia se utilizaron los siguientes **dispositivos**:

-4 Switch

-Servidor campus

-12 PCs

Asi mismo, la contraseña es: Cisco123

![WhatsApp Image 2022-11-02 at 9 07 41 PM](https://user-images.githubusercontent.com/72806691/199635677-54b04662-2cf2-444a-824e-9a9cc2bdb9ca.jpeg)

## _**CASA INTELIGENTE**_

![Imagen de WhatsApp 2022-11-02 a las 20 50 04](https://user-images.githubusercontent.com/72806691/199639087-560edaa6-d703-4eb7-904f-c302b6deb817.jpg)

En este caso la topologia implementada seria tipo estrella y para esta parte se utilizo un dispositivo llamado "Home Gateway" y lo dispositivos utilizados fueron:

-Home gateway

-Smartphone

-Laptop

-Light

-Wedcam

-Appliance

-PC

-Fan

-Power Meter

-Door

-Window

-Garage Door

-Modem

Además se tuvieron que configurar algunas condiciones con el proposito de hacer más dinamica e interactiva la casa. 

![Imagen de WhatsApp 2022-11-02 a las 22 08 21](https://user-images.githubusercontent.com/72806691/199641715-cf5c210d-2ed5-4f33-bf05-37e1c5484e0f.jpg)

Asi mismo se le configura al Home Gateway un usuario y una contraseña.

User:
Admin

Password:
Admin

## **_OFICINA_**

![Imagen de WhatsApp 2022-11-02 a las 22 13 28](https://user-images.githubusercontent.com/72806691/199641108-fe8afc96-d275-4244-81c4-58e52283e394.jpg)

Para esta red se utiliza la topología estrella utilizando los siguientes dispositivos:

-PC

-Servidor-PT

-Multiplayer

-Smartphone

-3 Laptop

-Tablet

-Access point

-Controlador

El usuario y la contraseña para el controlador son:

User:
Admin

Password:
Cisco123. 


Ademas se configuraron dos WLAN, donde la primera era para administración y la segunda es para Usuarios en general, para que el computador las pueda diferenciar se les asigno a cada WLAN con interfaz previamente configurada con una dirección IP, de la siguiente manera:

![Imagen de WhatsApp 2022-11-02 a las 22 37 07](https://user-images.githubusercontent.com/72806691/199643167-35ef59d7-7024-400d-b242-990e768228d6.jpg)

![Imagen de WhatsApp 2022-11-02 a las 22 32 03](https://user-images.githubusercontent.com/72806691/199642753-431b5769-5be0-4ca5-b459-a3813d60f2e0.jpg)



Acontinuación se puede observar el cableado estructurado desde la parte física

![1](https://user-images.githubusercontent.com/72806691/199638512-9f51a684-4fee-481d-8773-2ac9742a5715.jpg)

![Imagen de WhatsApp 2022-11-02 a las 21 04 02](https://user-images.githubusercontent.com/72806691/199638593-0cb24b9a-fa39-44fa-b2c2-b54cc012d3d4.jpg)




