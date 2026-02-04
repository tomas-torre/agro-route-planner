# Planejador de Visitas Técnicas Otimizado

Este projeto é um motor de planejamento logístico desenvolvido em Python/Jupyter Notebook para automatizar a agenda de visitas a cooperados. O sistema utiliza algoritmos de **agrupamento geográfico** e **regras de negócio temporais** para maximizar a eficiência das rotas e garantir o cumprimento de metas de visitas, em três capacidades (demanda, mínimo e máximo).

## Motivação e Contexto

O projeto nasceu de uma necessidade real: auxiliar minha namorada, que atua como **Agrônoma**, na organização logística de sua agenda de visitas técnicas aos cooperados no semestre. O desafio era transformar um volume alto de demandas em um cronograma semestral inteligente e previsível.

O motor do algoritmo foi construído para otimizar os recursos tanto do profissional quanto da cooperativa, focando em:

* **Eficiência Logística:** Através de "arranjos espaciais", o sistema agrupa cooperados próximos geograficamente para a mesma data, minimizando o tempo de estrada e o consumo de combustível.
* **Distribuição Igualitária:** O algoritmo foi desenhado para ser justo na distribuição dos atendimentos, garantindo que todos recebam uma atenção equilibrada e proporcional ao longo do período.
* **Garantia de Atendimento:** O código assegura que **todo cooperado** seja visitado **pelo menos uma vez por mês**, além de garantir que todos atinjam a meta mínima de visitas ao final do semestre.
* **Capacidade Operacional:** Respeita a capacidade de atendimento baseada na demanda da carteira do agrônoma, mas agora possui mais dois motores de cálculo para cenários de capacidade mínima e máxima do período.

> **Nota Técnica:** Otimizações futuras poderiam incluir a roteirização por estradas de terra específicas; contudo, na ausência desses dados (muitas vezes não mapeados), o algoritmo utiliza o cálculo de proximidade por coordenadas para gerar o melhor agrupamento possível.

---

## Funcionalidades

O script realiza o ciclo completo de planejamento, desde a geração de dados até a análise de custos logísticos:

1.  **3 Motores de Planejamento:** Distribui visitas ao longo de um semestre respeitando uma meta mínima (ex: N visitas/período) e capacidade diária, para 3 limites de capacidade (Demanda, mínimo e máximo)
2.  **Inteligência Geográfica:** Utiliza a técnica de "ponto âncora" e cálculo de distância Euclidiana/Haversine para agrupar visitas próximas no mesmo dia.
3.  **Regras de Negócio Estritas:**
    * Cálculo de viabilidade de atendimento dada capacidade e tempo disponíveis
    * Intervalo mínimo de 15 dias entre visitas ao mesmo cooperado.
    * Garantia de pelo menos 1 visita mensal por pessoa.
    * Capacidade operacional limitada a 3 visitas por dia.
4.  **Visualização de Rotas:** Gera mapas de dispersão com `matplotlib` para validar visualmente o agrupamento das rotas.
5.  **Cálculo de KM:** Estima a distância percorrida por dia considerando um ponto de partida fixo (Base).
6.  **Relatórios e Outputs:** Retorna relatórios e cronogramas completos de atendimento para todo o período (em lista e em tabela) em csv e gráficos em png prontos para suporte à tomada de decisão e acompanhamento dos atendimentos.  

---
Desenvolvido para otimização de fluxos de trabalho no agronegócio e assistência técnica.