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

![ROTEADOR - entrada 0](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/a0438452-71dc-4045-963a-2c21e761846a)

A nossa Rede 2 está conectado na entrada GigabitEthernet1/0, assim configuraremos o endereço IP com classe B, conforme a imagem abaixo:

![ROTEADOR - entrada 1](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/355e36a9-264b-4963-9766-87a7d5d00a29)

Por ultimo, a nossa Rede 3 está conectado na entrada GigabitEthernet2/0, assim configuraremos o endereço IP com classe C, conforme a imagem abaixo:
![ROTEADOR - entrada 2](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/d3e8f9f4-963e-4b93-8091-9a84223a6fd6)

** Agora vamos configurar cada computador de cada rede, com seus respectivos IPS **

![Computador - Rede 1](https://github.com/laillagaleno/network-packet-tracer/assets/82004991/268a6db6-b3ab-4587-a8fc-b0e5e5a6e3ed)

Você precisa configurar cada computador dessa rede entrando na interface de configuração do IP. Nela você terá que alterar o endereço IP do computador para um IP de classe A válido.