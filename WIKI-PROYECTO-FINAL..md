# **Metodología**:

![WhatsApp Image 2022-11-02 at 8 50 05 PM-2](https://user-images.githubusercontent.com/72806691/199634085-bb29fb2d-c3d1-4fd6-90e4-3f4ba151ee74.jpeg)

## _**CAMPUS**_

Se puede observar que en cada cluster, se encuentra una red diferente, que, permite mediante diferentes procesos y procedimientos llegar a los resultados requeridos para el proyecto


![WhatsApp Image 2022-11-02 at 8 50 05 PM](https://user-images.githubusercontent.com/72806691/199634380-40448d74-f472-4e2b-8bb1-754baa1abdbc.jpeg)


Para la red campus, se realizaron los procesos de: subneteo,configuracion DHCP, sub-interfaces, y protocolo PVRST(per vlan rapid spanning tree). Y adicionalmente se utilizo el debido cableado estructurado.
El DHCP configuro la direcciones de IP de la siguente manera:

![Imagen de WhatsApp 2022-11-02 a las 23 18 44](https://user-images.githubusercontent.com/72806691/199647589-e560357a-0071-4049-b85f-378f648b7e91.jpg)

esto previamente configurado con los rangos de subneto, que quedaron de la siguiente manera:

VLAN 35: 192.69.0.1-192.69.0.254

VLAN 20: 192.69.1.1-192.69.1.254

VLAN 40: 192.69.2.1-192.69.2.254

VLAN 55: 192.69.3.2-192.69.3.254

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

# _**Resultados**_

## _**//CAMPUS//**_

## _**Asignacion de IP a los computadores mediante DHCP:**_

![Imagen de WhatsApp 2022-11-02 a las 22 47 17](https://user-images.githubusercontent.com/72806691/199644705-e641908d-6947-462d-a6fa-0fb076ceaefe.jpg)

![Imagen de WhatsApp 2022-11-02 a las 22 45 32](https://user-images.githubusercontent.com/72806691/199643997-aaef276e-02e2-4e33-b101-e2329500659b.jpg)


## _**Creación y configuaración de VLANs:**_

![Imagen de WhatsApp 2022-11-02 a las 22 43 33](https://user-images.githubusercontent.com/72806691/199644953-1a9d88b5-c9aa-43a1-aa7f-52eace216116.jpg)


## _**Configuración Basica de los Switch y Router:**_

![Imagen de WhatsApp 2022-11-02 a las 22 46 32](https://user-images.githubusercontent.com/72806691/199644337-23f89efd-6583-4e2e-b00a-d5032fbfdd00.jpg)


![Imagen de WhatsApp 2022-11-02 a las 22 44 22](https://user-images.githubusercontent.com/72806691/199644386-3b668e7b-2b98-4306-bb9a-04381d35c6ae.jpg)


## _**Spanning Tree**_


![Imagen de WhatsApp 2022-11-02 a las 22 45 00](https://user-images.githubusercontent.com/72806691/199644055-4ef6f445-1c04-42d8-be61-a72bcf2ac1a4.jpg)


## _**Comprobación de creación de subinterfaces para intervlan-Routing:**_

![Imagen de WhatsApp 2022-11-02 a las 22 51 43](https://user-images.githubusercontent.com/72806691/199644568-d8487c30-2f6c-43c2-a8ee-945799c727ac.jpg)

![Imagen de WhatsApp 2022-11-02 a las 22 54 59](https://user-images.githubusercontent.com/72806691/199645026-9394281d-0724-4647-803b-829e0a9888b5.jpg)

## _**//CASA INTELIGENTE//**_

La conexión hecha mediante el home gateway nos demuestra que los dispositivos se conectaron correctamente y que desde la PC 18 podemos acceder a la interfaz de Home 

![Imagen de WhatsApp 2022-11-02 a las 23 00 46](https://user-images.githubusercontent.com/72806691/199645500-7222039d-8a2e-4a46-909b-a2036da37a87.jpg)


Ademas al interactuar de desde la interfaz de home, los dispositivos obedecen la indicaciones dadas.

## _**//OFICINA//**_

Se puede apreciar que se hizo una conexión exitosa ya que los dispositivos inalambricos estan asignados con la IP requerido por la gia del proyecto.

![Imagen de WhatsApp 2022-11-02 a las 23 08 58](https://user-images.githubusercontent.com/72806691/199646043-c500203d-2b59-419d-9baf-047614662a0d.jpg)

Además de que se puede acceder a la interfaz del controlador desde la PC admin 

![Imagen de WhatsApp 2022-11-02 a las 23 09 50](https://user-images.githubusercontent.com/72806691/199646185-092d6396-d27c-4881-a83e-ba1c843de4f9.jpg)

Se puede comprobar que el multilayer switch esta configurado correctamente gracias a la siguiente imagen:

![Imagen de WhatsApp 2022-11-02 a las 23 10 53](https://user-images.githubusercontent.com/72806691/199646221-257e1bd2-6734-41fe-be8a-7baf1fc2f8ea.jpg)

En la siguiente imagen se puede comprobar que RIP versión 2 quedo bien configurado

![Imagen de WhatsApp 2022-11-02 a las 23 21 57](https://user-images.githubusercontent.com/72806691/199647283-85e8c5ea-5ea0-4c72-8570-c3c197fb4a6d.jpg)

# _**CONCLUSIONES**_

Se logro crear las diferentes topologias de red pedidas y comprobar la respectiva conexión reforzando temas como subneteo, DHCP, router inter-VLAN, todo esto gracias al esfuerzo en equipo y se pudo aprender de manera autonoma algunos conceptos y procemientos no mostrados directamente en clase. 
