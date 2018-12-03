## Descrição
Responsável por realizar a lógica de movimentação do robô.  
Este modulo também é responsável por calcular o ponto intermediário para alcançar o ponto final, uma vez que esta função também faz parte da lógica de movimentação, assim como descrito no pseudo-código.

## Variáveis
```python
pub(geometry_msgs.msg.Twist)         # Publisher que escreve no nó do ros 'cmd_vel', alterando a velocidade do robô
```

## Métodos
<details><summary><b>move() => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Realiza a lógica de movimentação do robô para alcançar o ponto definido na variável params, fornecida pelo modulo 'data.py'.  
&emsp;Esta função realiza a movimentação por 1 periodo do rate, logo para alcançar um ponto final é necessário chama-la varias vezes.  

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;verdadeiro se o robô atingiu o ponto final.

</details>

<details><summary><b>new_waypoint() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula um novo ponto intermediário (como ilustrado no pseudo-código), alterando na variável params, fornecida pelo modulo 'data.py', as cordenadas x e y do ponto intermediário.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>