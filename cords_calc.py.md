## Descrição
Responsável pelo cálculo de cordenadas, tais como, distância entre dois pontos, yaw entre dois pontos, entre outros.

## Variáveis

## Métodos
<details><summary><b>desired_yaw() => float</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula o yaw necessário para se locomover em linha reta da posição atual até o ponto final.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;Yaw necessário para se locomover em linha reta da posição atual até o ponto final.

</details>

<details><summary><b>waypoint_yaw() => float</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula o yaw necessário para se locomover em linha reta da posição atual até o ponto intermediário.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;Yaw necessário para se locomover em linha reta da posição atual até o ponto intermediário.

</details>

<details><summary><b>yaw_to_point(x,y) => float</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula o yaw necessário para se locomover em linha reta da posição atual até um ponto (x, y)
qualquer.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1 -> x(float):  
&emsp;&emsp;Posição x  
&emsp;2 -> Y(float):  
&emsp;&emsp;Posição y  

<b>Saidas:</b><br/>
&emsp;Yaw necessário para se locomover em linha reta da posição atual até um ponto (x, y)
qualquer.

</details>

<details><summary><b>in_range_of_collision(p_x, p_y, range_x=1, range_y=3) => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se uma dada posição (p_x, p_y) está dentro de um dado range relativo ao robô, ou seja,
se o ponto está dentro da área de colisão do robô.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> p_x(float):  
&emsp;&emsp;posição em x  
&emsp;2-> p_y(float):  
&emsp;&emsp;posição em y  
&emsp;3-> range_x(float):  
&emsp;&emsp;distância em x  
&emsp;4-> range_y(float):  
&emsp;&emsp;distância em y  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>distance_between_points((p1_x, p1_y), (p2_x, p2_y)) => float</b></summary>

<b>Descrição:</b><br/>
&emsp;calcula a distância entre dois pontos

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> (p1_x, p1_y)(Tupla):  
&emsp;&emsp;coordenadas x e y do ponto 1  
&emsp;2-> (p2_x, p2_y)(Tupla):  
&emsp;&emsp;coordenadas x e y do ponto 2  

<b>Saidas:</b><br/>
&emsp;distância em linha reta entre dois pontos

</details>

<details><summary><b>relative_positions() => hash</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula a posição relativa do objeto mais proximo, utilizando o sensor a laser e sonar

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;Hash no formato:  
&emsp;&emsp;rel_positions:  
&emsp;&emsp;&emsp;- sonar_front_x  
&emsp;&emsp;&emsp;- sonar_front_y  
&emsp;&emsp;&emsp;- laser_x  
&emsp;&emsp;&emsp;- laser_y  

</details>