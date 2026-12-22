---
title: "Clipped or Unclipped? Finite-Sample Trade-offs for Averaged SGD under Heavy-Tailed Noise"
authors:
  [
    "Alexandra Suvorikova",
    "Egor Gladin",
    "Darina Dvinskikh",
    "Artem Agafonov",
    "Mohammad Alkousa",
    "Yuriy Dorn",
    "Vladislav Matyukhin",
    "Alexander Gasnikov",
  ]
date: 2026-11-16
venue: "ICLR 2027"
tag: "Paper"
type: "paper"
area: "optimization"
tags:
  [
    "stochastic optimization",
    "stochastic gradient descent",
    "gradient clipping",
    "Polyak-Ruppert averaging",
    "stochastic approximation",
    "high-probability guarantees",
    "heavy-tailed noise",
  ]
arxiv: "2609.32962"
pdf: "https://openreview.net/pdf?id=nNsH1TaHkL"
links:
  - { label: "Paper", url: "https://openreview.net/forum?id=nNsH1TaHkL" }
summary: "We compare clipped and unclipped Polyak-Ruppert averaged SGD under heavy-tailed noise: clipping need not improve the leading accuracy, and explicit finite-sample conditions show when it does not and what it costs."
ru:
  title: "С клиппированием или без него? Компромиссы для усреднённого SGD при шуме с тяжёлыми хвостами на конечных выборках"
  summary: "Мы сравниваем усреднённый SGD Поляка — Рупперта с клиппированием и без него при шуме с тяжёлыми хвостами: клиппирование не обязано улучшать ведущую точность, а явные конечновыборочные условия показывают, когда этого не происходит и какой ценой."
  tags:
    "stochastic optimization": "стохастическая оптимизация"
    "stochastic gradient descent": "стохастический градиентный спуск"
    "gradient clipping": "клиппирование градиента"
    "Polyak-Ruppert averaging": "усреднение Поляка — Рупперта"
    "stochastic approximation": "стохастическая аппроксимация"
    "high-probability guarantees": "гарантии с высокой вероятностью"
    "heavy-tailed noise": "шум с тяжёлыми хвостами"
  authors:
    "Alexandra Suvorikova": "Александра Суворикова"
    "Egor Gladin": "Егор Гладин"
    "Darina Dvinskikh": "Дарина Двинских"
    "Artem Agafonov": "Артём Агафонов"
    "Mohammad Alkousa": "Мохаммад Алькуса"
    "Yuriy Dorn": "Юрий Дорн"
    "Vladislav Matyukhin": "Владислав Матюхин"
    "Alexander Gasnikov": "Александр Гасников"
  body: |
    Клиппирование градиента широко используется для стабилизации обучения, но оно не обязательно повышает статистическую точность усреднённого SGD, даже при шуме с тяжёлыми хвостами. Мы выводим конечновыборочное сравнение усреднённого SGD Поляка — Рупперта с клиппированием и без него при конечных условных $p$-х моментах, $p\ge2$. Наш основной результат задаёт явные условия на точность и уверенность, при которых для $p>2$ гауссов член доминирует в оценке отклонения для варианта без клиппирования, так что клиппирование может не улучшать её ведущий порядок. Балансируя смещение от клиппирования и концентрацию, мы получаем оценку, в которой поправка на тяжёлые хвосты зависит от обратной вероятности отказа логарифмически, а не полиномиально. При $p=2$ это улучшает зависимость ведущей оценки от уверенности. Мы устанавливаем точность члена, отвечающего за тяжёлые хвосты, для варианта без клиппирования с помощью точной одномерной квадратичной рекурсии и распространяем сравнение на проекционный выпуклый SGD. Мы также доказываем конкретные издержки клиппирования: любой фиксированный конечный порог увеличивает асимптотическую дисперсию на скалярной гауссовской квадратичной функции, а клиппирование всего градиента может сдвинуть предельную точку при асимметричном шуме.
---

Gradient clipping is widely used to stabilize training, but it need not improve the statistical accuracy of averaged SGD, even under heavy-tailed noise. We derive a finite-sample comparison of clipped and unclipped Polyak-Ruppert averaged SGD under finite conditional $p$-th moments, $p\ge2$. Our main result gives explicit accuracy and confidence conditions under which, for $p>2$, the Gaussian term dominates the unclipped deviation bound, so clipping need not improve its leading order. By balancing clipping bias and concentration, we obtain a bound in which the heavy-tail correction depends logarithmically rather than polynomially on the inverse failure probability. At $p=2$, this improves the confidence dependence of the leading bound. We establish sharpness of the unclipped heavy-tail term through an exact one-dimensional quadratic recursion and extend the comparison to projected convex SGD. We also prove concrete costs of clipping: every fixed finite threshold increases asymptotic variance on a scalar Gaussian quadratic, while whole-gradient clipping can shift the limiting point under asymmetric noise.
