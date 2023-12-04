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

**Rede 1:** A rede 1 será composta por 10 computadores, 1 switch e 1 hub.
1. Conecte 7 computadores ao switch usando cabos Ethernet.
2. Conecte 3 computadores ao hub usando cabos Ethernet.
3. Conecte o hub ao switch usando cabos Ethernet.

**Rede 2:** A rede 2 será composta por 10 computadores, 1 switch e 1 hub.
1. Repita as etapas da Rede 1.

**Rede 3:** A rede 3 será composta por 5 computadores e 1 switch.
1. Conecte os computadores ao switch usando cabos Ethernet.

**Interligação das redes**

Conecte o roteador aos switches usando cabos Ethernet. Fique atento em identificar em qual porta de conexão eles estão sendo conectados! Nossa rede ficou assim:

![imag](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/1.png)

**Agora vamos configurar o roteador e os computadores para encaminhar o tráfego entre as redes.**

## Configuração dos endereços IP

Verifique em quais entradas estão ligadas os Switchs, depois disso, abra as configurações de endereçamento do roteador. Cada entrada de rede será configurado conforme a classe, endereçamento e mascara da tabela abaixo:

| Rede | Entrada | Classe| Endereço|
|----|----|----|----|
| 1 | GigabitEthernet0/0 | A | 120.0.0.1/8 |
| 2 | GigabitEthernet1/0 | B |130.0.0.1/16 |
| 3 | GigabitEthernet2/0 | C |200.0.0.1/24 |

Rede 1

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/2.png)

Rede 2

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/3.png)

Rede 3

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/4.png)

Agora precisamos fazer as rotas de endereçamento para cada endereço IP, conforme a imagem abaixo: 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/5.png)

**Agora configuraremos cada computador de cada rede, com seus respectivos IP**

Voce deverar adicionar o endereço IP de acordo com a porta que voce configurou no roteador para cada rede. Abaixo esta um exemplo da configuração de um computador de cada rede:

Rede 1:
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/6.png)

Rede 2:
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/7.png)

Rede 3:
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/8.png)

**Pronto! Agora vamos testar a comunicação entre cada rede**

# Teste da conectividade

Rede 1: Ping de um computador da rede para os demais 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/9.png)

Rede 2: Ping de um computador da rede para os demais 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/10.png)

Rede 3: Ping de um computador da rede para os demais
 
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/11.png)

Por fim, confira o teste de ping de um computador da Rede 1 -> Rede 2, e vice-versa. E o teste de pind de um computador da Rede 2 -> Rede 3, conforme o vídeo abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/Desafio%201.gif)

**Você chegou ao final desse desafio! Parabéns!**

Confira o arquivo completo desse projeto abaixo:

[Arquivo do Desafio 1](https://github.com/laillagaleno/network-packet-tracer/blob/main/P1.pkt)

**Vamos nos aprofundar mais? Vá para o próximo desafio! ->**
