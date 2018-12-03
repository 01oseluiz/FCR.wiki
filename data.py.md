## Descrição
Esta controller corresponde as ações para views de eventos, controlando somente a exibição de cada evento individual e a lista geral de eventos.

## Variáveis
```python
front_min (float)                    # menor distância do sonar frente
front_min_ang (float)                # ângulo
back_min (float)                     # menor distância do sonar back
back_min_ang (float)                 # ângulo
hokuyo_min (float)                   # menor distância do scan
hokuyo_min_ang (float)               # ângulo
hokuyo_ranges (Array)                # todos os ranges do scan
hokuyo_ang_inc (float)               # ângulo de incremento
abs_position_x (float)               # posição absoluta em x
abs_position_y (float)               # posição absoluta em y
abs_position_z (float)               # posição absoluta em z
roll (float)                         # 
pitch (float)                        # 
yaw (float)                          # 

params(hash):                        # Hash para parametros que guiaram o robô
    type_sensor (string)                # tipo do sensor a ser utilizado para desvio de colisões: (laser ou sonar)
    cord_x (float)                      # coordenada x do ponto final
    cord_y (float)                      # coordenada y do ponto final
    cord_range (float)                  # range de erro para alcance do ponto final
    waypoint_x (float)                  # coordenada x do ponto intermediário
    waypoint_y  (float)                 # coordenada y do ponto intermediário
```

## Métodos
<details><summary><b>initialize() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Inicializa os Subscribers para atualizar os dados do robô.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>is_data_initialized() => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se todos os dados já foram inicializados.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;retorna verdadeiro se todos os dados já foram inicializados

</details>

<details><summary><b>print_all_data() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Exibe no terminal todas as variáveis de data, e seus valores.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>set_params(key, value) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Altera o valor do hash params, definindo o valor dos parametros.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> key(string):  
&emsp;&emsp;chave do hash params  
&emsp;2-> value:    
&emsp;&emsp;valor a ser atribuido  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>callback_sonar_front(scan) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Atualiza os dados da menor distância e ângulo encontrado pelo sonar frontal.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> scan (sensor_msgs.msg.LaserScan):  
&emsp;&emsp;dados do sonar

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>callback_sonar_back(scan) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Atualiza os dados da menor distância e ângulo encontrado pelo sonar traseiro.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> scan (sensor_msgs.msg.LaserScan):  
&emsp;&emsp;dados do sonar

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>callback_hokuyo_scan(scan) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Atualiza os dados da menor distância e ângulo encontrado pelo laser. Também salva todos os
ranges obtidos e o ângulo de incremento.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> scan (sensor_msgs.msg.LaserScan):  
&emsp;&emsp;dados do scan

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>callback_pose(odometry) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Alimenta os dados de posição absoluta em x, y e z, e os dados de roll, pitch e yaw.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> scan (sensor_msgs.msg.Odometry):  
&emsp;&emsp;dados da odometria

<b>Saidas:</b><br/>
&emsp;

</details>