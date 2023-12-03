# Desafio 1: Montar uma rede de computadores para a empresa EHNOS

Neste desafio, você será responsável por montar uma rede de computadores para a empresa EHNOS. A empresa possui 25 computadores, divididos em três redes:

* Rede 1: 10 computadores com IP de classe A
* Rede 2: 10 computadores com IP de classe B
* Rede 3: 5 computadores com IP de classe C

A rede deve ser interligada com 2 hubs e 3 switches.

## Equipamentos

* 25 PCs Windows com uma placa de rede para conexão Gigabit Ethernet
* 3 switches com no mínimo 9 portas para conexão Gigabit Ethernet
* 2 hubs com no mínimo 4 portas para conexão Gigabit Ethernet
* 1 roteador com no mínimo três placas de rede para conexão Gigabit Ethernet

**Agora adicione esses equipamentos ao seu projeto no Packet Tracer!**

## Vamos montar!

### Rede 1
A rede 1 será composta por 10 computadores, 1 switch e 1 hub.
1. Conecte 7 computadores ao switch usando cabos Ethernet.
2. Conecte 3 computadores ao hub usando cabos Ethernet.
3. Conecte o hub ao switch usando cabos Ethernet.

### Rede 2
A rede 2 será composta por 10 computadores, 1 switch e 1 hub.
Repita as etapas da rede 1.

### Rede 3
A rede 3 será composta por 5 computadores e 1 switch.
1. Conecte os computadores ao switch usando cabos Ethernet.

### Interligação das redes
Conecte o roteador aos switches usando cabos Ethernet. Fique atento em identificar em qual porta de conexão eles estão sendo conectados!

Nossa rede ficou assim:

![imag](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/faf87ae7-01e5-47b1-957f-5aec64992d65)

**Agora vamos configurar o roteador e os computadores para encaminhar o tráfego entre as redes.**

## Configuração dos endereços IP
Verifique em quais entradas estão ligadas os Switchs, depois disso abra as configurações do roteador e para a Rede 1, nosso Switch está conectado na entrada GigabitEthernet0/0, assim configuraremos o endereço IP com classe A, conforme a imagem abaixo: 

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/333be726-277f-4ca6-a628-b244599618c8)

A nossa Rede 2 está conectado na entrada GigabitEthernet1/0, assim configuraremos o endereço IP com classe B, conforme a imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/19846740-9699-42cd-957d-ab131431decc)

Por ultimo, a nossa Rede 3 está conectado na entrada GigabitEthernet2/0, assim configuraremos o endereço IP com classe C, conforme a imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/9aeb09c4-edc5-43b5-a18f-151c05e6a589)

Agora precisamos fazer as rotas para cada endereço IP: 
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/543205f3-95df-4433-9d50-792ec9dce66d)

**Agora vamos configurar cada computador de cada rede, com seus respectivos IP**

Voce deverar adicionar o endereço IP de acordo com a porta que voce configurou no roteador para cada rede. Abaixo esta um exemplo da configuração de um computador de cada red:

Rede 1:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/18e8a71a-a488-4f46-bcae-b6c5f4e56394)

Rede 2:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/f0499572-e5ce-4ee3-8547-d76bd69a04b6)

Rede 3:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/5c89bc96-4e1b-4fe1-bf39-0f1787bdaea2)

**Pronto! Agora vamos testar as comunicação entre cada rede**

# Teste da conectividade
Rede 1: 
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/e9863fa8-4fe5-4009-bead-f53c6bd22dff)

Rede 2: 
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/f9899960-cf3b-4920-88b3-533e32cbec3a)

Rede 3:
![image](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/27417a02-2f4a-4e96-930a-4ded1e1fd0fc)

Por fim, confura o teste de conexão do ping de um pc da rede 1 na rede 2, e virce versa. e um ping da rede 2 na rede 3:


https://github.com/laillagaleno/network-packet-tracer/assets/82004991/aa488f3f-90b4-4349-b6d0-63383178aac8

[Arquivo do Desafio 1](https://github.com/laillagaleno/network-packet-tracer/blob/main/P1.pkt)