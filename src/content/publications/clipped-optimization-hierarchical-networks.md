---
title: "Clipped Optimization over Hierarchical Networks under Generalized Smoothness"
authors: ["Ilya Kuruzov", "Aleksandr Lobanov"]
date: 2026-11-14
venue: "ICLR 2027"
tag: "Paper"
type: "paper"
area: "optimization"
tags:
  [
    "hierarchical optimization",
    "federated learning",
    "decentralized optimization",
    "gradient clipping",
    "gradient tracking",
    "generalized smoothness",
    "two-phase convergence",
  ]
pdf: "https://openreview.net/pdf?id=IkJDyUWfVA"
links:
  - { label: "Paper", url: "https://openreview.net/forum?id=IkJDyUWfVA" }
summary: "We develop clipped federated and gradient-tracking methods for hierarchical optimization under $(H_0,H_1)$-smoothness, with nonconvex guarantees and two-phase convex convergence."
ru:
  title: "Клиппированная оптимизация в иерархических сетях при обобщённой гладкости"
  summary: "Мы разрабатываем методы с клиппированием для федеративной и распределённой иерархической оптимизации при $(H_0,H_1)$-гладкости с гарантиями сходимости в невыпуклом случае и двухфазной сходимостью в выпуклом."
  tags:
    "hierarchical optimization": "иерархическая оптимизация"
    "federated learning": "федеративное обучение"
    "decentralized optimization": "децентрализованная оптимизация"
    "gradient clipping": "клиппирование градиента"
    "gradient tracking": "отслеживание градиента"
    "generalized smoothness": "обобщённая гладкость"
    "two-phase convergence": "двухфазная сходимость"
  authors:
    "Ilya Kuruzov": "Илья Курузов"
    "Aleksandr Lobanov": "Александр Лобанов"
  body: |
    Иерархические обучающиеся системы сочетают федеративную агрегацию внутри групп клиентов с децентрализованной коммуникацией между хабами. Мы изучаем оптимизацию в такой постановке при $(H_0,H_1)$-гладкости, где локальный уровень гладкости может расти с неоптимальностью функции. Эта модель особенно удобна для иерархических целей, поскольку усреднение сохраняет параметр роста кривизны $H_1$, а гетерогенность входит через аддитивный дефект интерполяции. Основная трудность — локальность, так как соответствующее неравенство спуска справедливо только для достаточно малых смещений. Поэтому мы применяем клиппирование на обоих уровнях иерархии: клиенты клиппируют градиенты перед агрегацией, а хабы клиппируют шаг оптимизации и оставляют трекер градиента без изменений. Мы доказываем гарантии сходимости в невыпуклом случае для полученных федеративных, децентрализованных и иерархических методов с ускоренной зависимостью от спектрального разрыва сети. Для выпуклых целей тот же механизм приводит к двум фазам: линейной сходимости, пока клиппирование активно, с последующим режимом $O(1/K)$. При сильной выпуклости обе фазы линейны.
---

Hierarchical learning systems combine federated aggregation within groups of clients with decentralized communication across hubs. We study optimization in this setting under $(H_0,H_1)$-smoothness, where the local smoothness level may grow with function suboptimality. This model is particularly convenient for hierarchical objectives because averaging preserves the curvature-growth parameter $H_1$, with heterogeneity entering through an additive interpolation defect. The main difficulty is locality, since the corresponding descent inequality is valid only for sufficiently small displacements. We therefore use clipping at both levels of the hierarchy: clients clip gradients before aggregation, while hubs clip the optimization step and leave the gradient tracker unchanged. We prove nonconvex convergence guarantees for the resulting federated, decentralized, and hierarchical methods, with accelerated dependence on the network spectral gap. For convex objectives, the same mechanism leads to two phases: linear convergence while clipping is active, followed by an $O(1/K)$ regime. Under strong convexity, both phases are linear.
