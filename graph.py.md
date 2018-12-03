## Descrição
Responsável por ler o arquivo que define o mapa topológico e criar em memória o grafo do mapa.

## Variáveis
```python
arr_nodes[node]:                            # Array contendo todos os nós, onde cada nó é um hash:
    - center (Array[int])                     # Ponto central de um nó (p_x, p_y)
    - connected_nodes (Array[int])            # Array de nós que estão conectado a este nó
    - edges (Array[Array[float]])             # Conjunto de pontos (p_x, p_y) que constituem a área do nó
    - node                                    # Número do nó
```
## Métodos
<details><summary><b>initialize() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Realiza a leitura do arquivo e inicializa o arr_nodes com os dados de cada nó.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>is_grapho_initialized() => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se o arr_nodes já foi inicializado

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;retorna verdadeiro se arr_node já foi inicializado

</details>

<details><summary><b>my_node() => int</b></summary>

<b>Descrição:</b><br/>
&emsp;dado a posição atual do robô, calcula em qual nó do grafo ele esta.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;número correspondente ao nó

</details>

<details><summary><b>is_connected_node(n_grapho) => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se um dado nó esta conectado ao nó atual do robô.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> n_grapho(int):  
&emsp;&emsp; número do nó no grafo.

<b>Saidas:</b><br/>
&emsp;verdadeiro se o dado nó está conectado ao nó atual.

</details>

<details><summary><b>is_inside_of_node((p_x, p_y), edges) => boolean</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se um dado ponto esta dentro da área de um nó.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> (p_x, p_y) (tupla):  
&emsp;&emsp;cordenadas x e y do ponto.  
&emsp;2-> edges (Array[Array[float]]):  
&emsp;&emsp;pontos que formam a área do nó.  

<b>Saidas:</b><br/>
&emsp;verdadeiro se o ponto esta dentro da área.

</details>

<details><summary><b>calc_route(final_node) => Array[int]</b></summary>

<b>Descrição:</b><br/>
&emsp;Calcula a rota minima em quantidade de nós, para se deslocar do nó atual até um dado nó final.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> final_node (int):  
&emsp;&emsp;número correspondente ao nó final

<b>Saidas:</b><br/>
&emsp;conjunto de nós em ordem que devem ser visitados para atingir o nó final.

</details>

<details><summary><b>convert_graph_to_py_format() => hash</b></summary>

<b>Descrição:</b><br/>
&emsp;Converte o formato de grafo utilizado 'arr_nodes' para o formato de grafo em hash utilizado pelo padrão do python.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;Grafo em formato de hash onde a chave é o numero do nó e o valor e o conjunto de nós ligados.

</details>

<details><summary><b>find_shortest_path(graph, start, end, path=[]) => Array</b></summary>

<b>Descrição:</b><br/>
&emsp;Busca pelo caminho com menor quantidade de nós para se deslocar do nó inicial até o nó final.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> graph(hash):  
&emsp;&emsp;grafo em formato de hash, onde a chave é o numero do nó e o valor e o conjunto de nós ligados.  
&emsp;2-> start(int):  
&emsp;&emsp;número do nó inicial  
&emsp;3-> end(int):  
&emsp;&emsp;número do nó final  
&emsp;4-> path(Array):  
&emsp;&emsp;nós que deseja-se obrigatóriamente visitar no meio da rota  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>print_all_nodes() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Exibe no terminal todos os nós e seus atributos.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>