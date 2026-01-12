# Planejador de Visitas Técnicas Otimizado

Este projeto é um motor de planejamento logístico desenvolvido em Python/Jupyter Notebook para automatizar a agenda de visitas a cooperados. O sistema utiliza algoritmos de **agrupamento geográfico** e **regras de negócio temporais** para maximizar a eficiência das rotas e garantir o cumprimento de metas de visitas.

## Motivação e Contexto

O projeto nasceu de uma necessidade real: auxiliar minha namorada, que atua como **Agrônoma**, na organização logística de sua agenda de visitas técnicas aos cooperados. O desafio era transformar um volume alto de demandas em um cronograma semestral inteligente e previsível.

O motor do algoritmo foi construído para otimizar os recursos tanto do profissional quanto da cooperativa, focando em:

* **Eficiência Logística:** Através de "arranjos espaciais", o sistema agrupa cooperados próximos geograficamente para a mesma data, minimizando o tempo de estrada e o consumo de combustível.
* **Distribuição Igualitária:** O algoritmo foi desenhado para ser justo na distribuição dos atendimentos, garantindo que todos recebam uma atenção equilibrada e proporcional ao longo do período.
* **Garantia de Atendimento:** O código assegura que **todo cooperado** seja visitado **pelo menos uma vez por mês**, além de garantir que todos atinjam a meta mínima de visitas ao final do semestre.
* **Capacidade Operacional:** Respeita o limite de no máximo 3 atendimentos por dia, permitindo que a agrônoma mantenha a qualidade do suporte técnico sem sobrecarga.

> **Nota Técnica:** Otimizações futuras poderiam incluir a roteirização por estradas de terra específicas; contudo, na ausência desses dados (muitas vezes não mapeados), o algoritmo utiliza o cálculo de proximidade por coordenadas para gerar o melhor agrupamento possível.

---

## Funcionalidades

O script realiza o ciclo completo de planejamento, desde a geração de dados até a análise de custos logísticos:

1.  **Motor de Planejamento:** Distribui visitas ao longo de um semestre respeitando uma meta mínima (ex: N visitas/período) e capacidade diária.
2.  **Inteligência Geográfica:** Utiliza a técnica de "ponto âncora" e cálculo de distância Euclidiana/Haversine para agrupar visitas próximas no mesmo dia.
3.  **Regras de Negócio Estritas:**
    * Intervalo mínimo de 15 dias entre visitas ao mesmo cooperado.
    * Garantia de pelo menos 1 visita mensal por pessoa.
    * Capacidade operacional limitada a 3 visitas por dia.
4.  **Visualização de Rotas:** Gera mapas de dispersão com `matplotlib` para validar visualmente o agrupamento das rotas.
5.  **Cálculo de KM:** Estima a distância percorrida por dia considerando um ponto de partida fixo (Base).

## Tecnologias Utilizadas

* **Pandas:** Manipulação de dados e geração de matrizes.
* **NumPy:** Cálculos matemáticos e simulações.
* **SciPy (cdist):** Cálculo de matrizes de distância para agrupamento.
* **Matplotlib:** Visualização gráfica das rotas.

## Configurações do Algoritmo

As principais variáveis de controle podem ser ajustadas no início do código:

| Parâmetro | Descrição | Valor Padrão |
| :--- | :--- | :--- |
| `MIN_VISITAS_META` | Meta de visitas por cooperado no período | 6 |
| `DISTANCIA_MIN_DIAS` | Janela de descanso entre visitas | 15 dias |
| `CAPACIDADE_MAX_DIA` | Limite de cooperados visitados por dia | 3 |
| `PONTO_PARTIDA` | Coordenadas da sede para cálculo de KM | São Paulo (Centro) |

## Outputs Gerados

O projeto exporta automaticamente 6 relatórios em formato `.csv` para análise:

1.  `1_lista_detalhada.csv`: Log sequencial de todos os agendamentos.
2.  `2_cronograma_tabulado.csv`: Visão de calendário (Manhã/Tarde/Extra).
3.  `3_evolucao_visitas.csv`: Acompanhamento acumulado da meta por cooperado.
4.  `4_total_por_cooperado.csv`: Resumo final de atendimentos.
5.  `5_relatorio_final_mensal.csv`: Matriz de distribuição mensal (ideal para gestão).
6.  `6_cronograma_com_km.csv`: Cronograma final com estimativa de quilometragem diária.

---
Desenvolvido para otimização de fluxos de trabalho no agronegócio e assistência técnica.