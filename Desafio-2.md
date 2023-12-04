Nesse desafio, você de fazer uma nova rede de computadores para o novo prédio da empresa EHNOS. Esse novo prédio conta com 20 computadores, sendo 1 servidor responsável por distribuir endereçamento automático entre os computadores. Tomo nota: 
* Use 2 roteadores Wi-Fi
* Dos 20 computadores, 15 são computadores e 5 são por Wi-Fi (notebooks)
* Os dois prédios devem ter internet e compartilharem os arquivos.
* Dos 20 computadores, 15 com IP classe A e 5 com WiFi de IP classe B.

## Equipamentos
* 15 PCs Windows com uma placa de rede para conexão Gigabit Ethernet.
* 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
* 1 Switch com no mínimo 16 portas para conexão Gigabit Ethernet.
* 2 Access Point com uma porta para conexão Gigabit Ethernet.
* 1 Roteador com no mínimo 3 placas de rede para conexão Gigabit Ethernet e 1 serial.
* 1 Roteador com no mínimo 1 placas de rede para conexão Gigabit Ethernet e 2 serial.

**Agora adicione esses equipamentos ao seu projeto no Packet Tracer e faça as modificações necessárias!**

## Vamos montar!

Para a rede 1, instale um switch e conecte 14 computadores e o servidor, usando cabos de Ethernet. Para a rede 2, instale um roteador Wi-Fi para conectar três notebooks. Para a rede 3, instale outro ponto de acesso Wi-Fi para conectar dois notebooks.

**Interligação das redes**

Conecte o roteador ao switch e aos pontos de acesso Wifi usando cabos Ethernet. Fique atento em identificar em qual porta de conexão eles estão sendo conectados!

**Interligação dos prédios**
Adicionar um roteador em 2 portas serial e uma de conexão GigabiteEthernet, ele servirá para conectar os dois prédios e o servidor de internet. Conecte cada roteador de cada prédio em uma porta serial, com cabo Serial DTE, bom para longas distâncias.

**Servidor de internet**

Adicione um servidor e o conecte a porta Gigabit do roteador central.

Nossa rede ficou assim:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/12.png)

**Agora configuraremos cada roteador e computador.**

## Configurando o servidor DNS
1. Clique no servidor e, no menu superior, selecione Services. Clique em DNS e, em seguida, em On. 
2. Para adicionar registros DNS, clique em Records. Em seguida, selecione o tipo de registro que deseja adicionar e insira os valores necessários. No nosso exemplo colocamos o nome de domínio como "ehnos.com" e o endereço IP "210.100.10.2":
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/13.png)

Configuração da rede: 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/14.png)

## Configurando o Roteador que interliga os dois prédios
Verifique em quais redes estão ligadas em cada entrada do roteador, depois disso, abra as configurações de endereçamento do roteador. Cada entrada de rede será configurado conforme a classe, endereçamento e mascara da tabela abaixo:
| Equipamento | Entrada | Classe | Endereço |
|------|---------|--------|----------|
| Roteador prédio 1 |  Serial0/0 | C | 200.100.10.1/24 |
| Roteador prédio 2 |  Serial1/0 | C | 208.100.10.1/24 |
| Servidor Internet |  GigabitEthernet2/0 | C | 210.100.10.1/24 |

Configure a tabela de roteamento com esses endereços IP:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/15.png)

**Acrescente também o endereço 208.100.10.1/24 na tabela de roteamento do roteador do Prédio 1**

## Configuração dos endereços IP no Prédio 2
Verifique em quais redes estão ligadas em cada entrada do roteador central do prédio 2, depois disso, abra as configurações de endereçamento do roteador. Cada entrada de rede será configurado conforme a classe, endereçamento e mascara da tabela abaixo:
| Rede | Entrada | Classe | Endereço |
|------|---------|--------|----------|
| 1 |  GigabitEthernet0/0 | A | 110.0.0.1/8 |
| 2 |  GigabitEthernet1/0 | B | 150.0.0.1/16 |
| 3 |  GigabitEthernet2/0 | B | 160.0.0.1/16 |
| Roteador Central |  Serial4/0 | C | 200.100.10.2/24 |

Rede 1:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/16.png)

Rede 2:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/17.png)

Rede 3:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/18.png)

Serial:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/19.png)

Agora precisamos fazer as rotas de endereçamento para cada endereço IP, conforme a imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/20.png)

**Agora configuraremos cada computador de cada rede, com seus respectivos IP**

## Configurar os dispositivos de rede

Após instalar a infraestrutura de rede, é hora de configurar os dispositivos de rede. Isso inclui a configuração dos endereços IP, máscaras de rede e gateways padrão.

Para a **Rede 1**, configure o servidor DHCP para atribuir endereços IP automaticamente aos 14 computadores.

#### Configurando o servidor DHCP
Clique no servidor e, no menu superior, selecione Services. Clique em DHCP e, em seguida, em On. Configure colocando o gateway, o DNS, o endereço IP e a máscara, como na imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/21.png)

Além disso, configure o IP desse computador/servidor, como na imagem abaixo:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/22.png)

Para a **Rede 2 e 3**, configure o ponto de acesso Wi-Fi com uma senha de acesso.

#### Configurando o Wifi
Acesse as configurações de cada roteador Wifi, informe o nome da rede, o método de autenticação e o tipo de criptografia, conforma as imagens abaixo:

Rede 2: 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/23.png)

Rede 3: 

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/24.png)

**Agora configure o endereçamento desse roteador conforme a imagem abaixo:**

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/25.png)

**Agora configure a rede LAN, conforme a imagem abaixo:**

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/26.png)

#### Conectando cada notebook 
Acesse as configurações do computador em 'PC Wireless' e selecione "Connect". Procure a rede Wifi que deseja conectar e forneça a senha da rede:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/27.png)

# Teste de conectividade
Rede 1 do prédio 2: Ping de um computador na rede

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/28.png)

Rede 2 do prédio 2: Ping de um notebook para outro notebook na rede:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/29.png)

Rede 3 do prédio 2: Ping de um notebook para outro notebook na rede:

![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/30.png)


Acesso à Internet de um dos computadores do Prédio 2:
![image](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/31.png)

Ping de um computador do Prédio 2 no Prédio 1:


![imagem](https://github.com/laillagaleno/network-packet-tracer/blob/main/prints/Desafio2.gif)


**Você chegou ao final desse desafio! Parabéns!**

Confira o arquivo completo desse projeto abaixo:

[Arquivo do Projeto 2](https://github.com/laillagaleno/network-packet-tracer/blob/main/P2.pkt)




