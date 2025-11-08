# Rota Inteligente: Otimização de Entregas com Algoritmos de IA
**Autor:** Rafael Silva  
**Disciplina:** Artificial Intelligence Fundamentals  
**Projeto:** Otimização de rotas e agrupamento de entregas para "Sabor Express"

## 1. Problema
A Sabor Express enfrenta atrasos e custos altos por rotas feitas manualmente. Objetivo: reduzir tempo/distância de entrega sugerindo rotas mais eficientes e agrupando pedidos próximos em zonas para cada entregador.

## 2. Abordagem adotada
- Representamos a cidade como um grafo direcionado/indirecionado (nós = bairros/pontos; arestas = ruas com peso = tempo estimado ou distância).
- Para achar caminhos usamos **A\*** (heurística Euclidiana) para rotas entre pontos.
- Para horários de pico e muitos pedidos: usamos **K-Means** para agrupar entregas por proximidade e depois calculamos rotas ótimas dentro de cada cluster (solução heurística: Nearest Neighbor + A\* para sub-rotas).
- Implementações auxiliares: BFS e DFS para comparação didática.

## 3. Arquivos principais (ver estrutura)
- `/src` — código-fonte (Astar, clustering, utils)
- `/data` — CSVs com mapa e pedidos
- `/docs` — gráficos, prints, diagrama do grafo
- `README.md`, `requirements.txt`, `run_pipeline.sh`

## 4. Dados
- `data/graph_edges.csv` — lista de arestas (u,v,dist_km,tempo_min)
- `data/nodes.csv` — id,x,y (coordenadas)
- `data/orders.csv` — order_id,node_id,tempo_pedido,janela_min,janela_max,volume

(Exemplos nos arquivos `data/*.csv`)

## 5. Algoritmos usados
- **A\***: busca heurística para menor caminho entre nó de entrega e destino.
- **K-Means**: clusteriza pedidos por (x,y) para formar zonas de entrega.
- **Heurística de Roteamento**: para cada cluster, uso Nearest Neighbor com A\* entre pares (melhoria: 2-opt opcional).
- Comparação com rotas manuais simuladas.

## 6. Métricas de avaliação
- Distância total percorrida (km).
- Tempo total estimado (min).
- Tempo médio por entrega (min).
- Consumo estimado de combustível (approx).
- Silhouette score dos clusters (compactness).
- Tempo de execução do algoritmo.
- Comparação: percentual de melhoria sobre rota manual.

## 7. Resultados e discussão
(Coloque tabelas/figuras do `docs/` — exemplo: redução de X% na distância em simulação com 50 pedidos.)

## 8. Limitações e melhorias futuras
- Integração com tráfego em tempo real (APIs), RL para roteamento dinâmico, MILP para alocação ótima de entregadores, políticas de janelas de entrega mais sofisticadas.

## 9. Como executar
1. `git clone <repo>`  
2. `python -m venv venv && source venv/bin/activate`  
3. `pip install -r requirements.txt`  
4. `python src/pipeline.py --graph data/graph_edges.csv --orders data/orders.csv`  

## 10. Referências
- UPS ORION case study, Medium: "Optimizing Logistics: Clustering e MILP", ResearchGate: "AI-Powered Route Optimization", etc.
