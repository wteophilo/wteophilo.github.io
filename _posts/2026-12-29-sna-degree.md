---
layout: post
title: Social Network Analysis - Degree
date: 2026-12-29 19:06 +0000
tags: [Data Science]
---

Dando continuidade ao post anterior sobre [SNA][primeiro-post-sna], hoje vou falar um pouco sobre métricas. As métricas que vou abordar hoje são:

- Degree
- Degree Ponderado

As métricas que comentei acima são conhecidas como métricas de centralidade, ou seja, são métricas de importância de um nó em uma rede.

### Degree

Medida referente à quantidade de links que um determinado nó possui (para uma rede não direcionada).

Para redes direcionadas:

Out-degree: refere-se à quantidade de links que saem de um determinado nó.
In-degree: é o número de links que o mesmo nó recebe.

Por fim, no caso das redes direcionadas, o degree vai ser a soma do in-degree e do out-degree.

### Degree Ponderado (Grau Ponderado)

É uma generalização do degree que leva em conta o peso dos links (quando existem).

Exemplo de Cálculo de Degree

Olhando para a imagem do grafo abaixo, vou calcular o degree e o degree ponderado. Lembrando que é um grafo não direcionado.

![grafo.png]({{ site.baseurl }}/assets/img/sna_degree/grafo.png)

| ID  | Degree | Degree Ponderado |
| --- | ------ | ---------------- |
| A   | 2      | 10               |
| B   | 2      | 7                |
| C   | 3      | 4                |
| D   | 1      | 1                |

Por enquanto é só isso, nos vemos na próxima.

[primeiro-post-sna]: https://wteophilo.github.io/2026/12/26/sna-parte1.html
