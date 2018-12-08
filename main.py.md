## OBJETIVOS
- Deslocar o robô por 10 nós do mapa topológico
- Construir a grade de ocupação de cada nó visitado
- Com o mapa contruido ir de um ponto A ao ponto B
- Não colidir com nenhum objeto ao deslocar-se de A a B
- Exibir no terminal a posição do robô em realação ao mapa ocupacional e topológico

## ABORDAGEM UTILIZADA
### Mover do nó inicial para o nó B e criar o mapa ocupacional para cada nó
- Realizar uma leitura 360 do ambiente para o primeiro nó, verificando o que há atrás
- Calcular a rota para até o nó B
- Andar x distância em diração ao proximo nó, e realizar um escaneamento para o mapa
- Ao cruzar de um nó para o outro, salvar o mapa no arquivo e inicializar outro mapa para o nó atual
- Repetir até o ultimo nó
- Ao chegar no centro do nó final, realizar um untimo escaneamento e salvar o mapa

### Mover do ponto inicial para o ponto final, exibindo a posição do robo no mapa no terminal
- Calcular a rota até o ponto final
- Ler do arquivo o mapa do nó atual
- Andar uma distância x em direção ao próximo nó, e exibir na tela o mapa com a posição do robo atual
- Repetir até o ultimo nó
- Ao chegar no centro do ultimo nó, mover o robo até o ponto entrado pelo usuario