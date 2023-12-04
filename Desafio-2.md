# Desafio 2
Nesse desafio, você de fazer uma nova rede de computadores para o novo prédio da empresa EHNOS. Esse novo prédio conta com 20 computadores, divididos em três redes: 
* Rede 1: 14 computadores com IP de classe A
* Rede 2: 3 notebooks com IP de classe B
* Rede 3: 2 notebooks com IP de classe B

Na rede deve ter um serviço de endereço automatizado para a rede e 2 roteadores WiFi. Os dois prédios devem ter internet e compartilharem os arquivos.

## Equipamentos

* 19 PCs Windows com uma placa de rede para conexão Gigabit Ethernet
* 1 switches com no mínimo 201 portas para conexão Gigabit Ethernet
* 2 roteador com no mínimo três placas de rede para conexão Gigabit Ethernet
* 2 servidores
* 2 wireless com no minimo uma placa de rede para conexão 

**Agora adicione esses equipamentos ao seu projeto no Packet Tracer!**

## Vamos montar!

Para a rede 1, instale um switch de no minimo 20 portas para conectar os 14 computadores e o servidor. O servidor deve ser conectado ao switch usando um cabo Ethernet diretamente. Para a rede 2, instale um ponto de acesso Wi-Fi para conectar os três notebooks. Para a rede 3, instale outro ponto de acesso Wi-Fi para conectar os dois notebooks.

#### Interligação das redes
Conecte o roteador ao switche e os wireless usando cabos Ethernet. Fique atento em identificar em qual porta de conexão eles estão sendo conectados! Para a Rede 1 usamos o endereço 110.0.0.1/16. Para a Rede 2 usamos o endereço 150.0.0.1/16. Para a Rede 3 usamos o endereço 160.0.0.1/16.

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/cf1c50d6-990f-4b5d-bd3b-bcf130b936f1)

Configure a tabela de roteamento:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/6da6984e-883f-465d-ae8d-f6c38d0ee695)


## Configurar os dispositivos de rede

Depois de instalar a infraestrutura de rede, é hora de configurar os dispositivos de rede. Isso inclui a configuração dos endereços IP, máscaras de rede e gateways padrão.

Para a rede 1, configure o servidor DHCP para atribuir endereços IP automaticamente aos 14 computadores.

#### Configurando o servidor DHCP
Clique no servidor e, no menu superior, selecione Services. Clique em DHCP e, em seguida, em On. Configure colocando o gateway, o DNS, o endereço IP e a máscara, como na imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/bd4af662-4d78-4458-a481-50803b3c8d69)

Para a rede 2 e 3, configure o ponto de acesso Wi-Fi com uma senha de acesso.

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/c0da0d72-0573-405e-9577-a4ecbe4acd0a)

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/16b1517d-fecd-4c50-a41b-632e51c49f84)

## Interligação dos prédios
Adicionar um roteador em 2 portas serial e uma de conexão GigabiteEthernet, ele sevidar para conectar os dois prédios e o servidor de internet.

Conexão com o Prédio 2
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/892aac73-0d19-4781-8c0d-350e7a73ee84)

Conexão com o Prédio 1
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/8b1f13ba-33a8-4584-93f5-bd3c81127c37)

Servidor de internet no Roteador 3:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/e2cd07f3-850d-4dc5-a389-844bf538f0ce)

Acrescente as rotas que esse roteador deverar se comunicar
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/42442762-6b28-4fb3-95b8-e7e31f7bc93f)


A estrutura ficara assim:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/fd009fef-94a3-488b-b6fd-792ba6512e2b)


## Configurando o servidor DNS
1. Clique no servidor e, no menu superior, selecione Services. Clique em DNS e, em seguida, em On. 
2. Para adicionar registros DNS, clique em Records. Em seguida, selecione o tipo de registro que deseja adicionar e insira os valores necessários. No nosso exemplo colocamos o nome de domínio como "ehnos.com" e o endereço IP "210.100.10.2":

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/ca19799e-7f66-4b8c-a5fa-b373ee1dd691)


![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/9eb0bcc7-7197-4d23-85f7-7a621014648b)

teste de 










