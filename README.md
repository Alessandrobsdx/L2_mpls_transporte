# L2_mpls_transporte

Estudo de caso L2Circuit tradicional, ponto a ponto matriz para filial.





![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/matriz-filial.png)




Pela imagem acima temos dois firewalls matriz do lado direito e filial do lado esquerdo eles estao ligados pela vlan 100, se olhamos no switch metro-01 pode verificar na porta ethernet 0/3, que esta em modo access na vlan100


![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/vlan100.png)


A interface ethernet 0/0 esta em modo trunk, e autorizando alguns vlans como esta na foto abaixo.


![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/trunk.png)


Pelo lado da matriz no switch metro-03 se verificar as interfaces estarão com a mesma configuração.



![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/metro-03.png)


Vamos verificar questão dos PES (eVOS2) e (eVOS3), configurações de vlans e l2circit.

(eVOS2)

![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/evos2.png)

(eVOS3)

![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/evos3.png)


No PE (eVOS2), vamos checar as a conexão e verificar se o tunnel esta up.


![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/evos2-tunnel.png)

No PE (eVOS3), vamos checar as a conexão e verificar se o tunnel esta up.


![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/evos3-tunnel.png)


Por fim, testa ping da matriz para filial, e filial para matriz.


Matriz.

![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/matriz.png)


Filial.

![alt text](https://github.com/Alessandrobsdx/L2_mpls_transporte/blob/main/filial.png)





