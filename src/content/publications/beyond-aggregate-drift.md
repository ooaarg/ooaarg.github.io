---
title: "Beyond Aggregate Drift: Optimal Client-Specific Windows in Federated Learning"
authors:
  [
    "Yuriy Dorn",
    "Dmitrii Vishovan",
    "Kirill Novoselov",
    "Ilya Kuruzov",
    "Darina Dvinskikh",
    "Alexander Gasnikov",
  ]
date: 2026-11-12
venue: "ICLR 2027"
tag: "Paper"
type: "paper"
area: "optimization"
tags:
  ["federated learning", "non-stationary optimization", "distribution drift"]
arxiv: "2610.15543"
pdf: "https://openreview.net/pdf?id=k3Fq32o5Lm"
links:
  - { label: "Paper", url: "https://openreview.net/forum?id=k3Fq32o5Lm" }
summary: "We give each federated client its own memory window sized to its noise, arrival rate, and drift, and show the tracking error is never worse than any common window — strictly better when noise and drift vary across clients."
ru:
  title: "За пределами совокупного дрейфа: оптимальные окна для каждого клиента в федеративном обучении"
  summary: "Мы даём каждому клиенту федеративного обучения собственное окно памяти, настроенное на его шум, интенсивность поступления данных и скорость дрейфа, и показываем, что ошибка отслеживания никогда не хуже, чем у любого общего окна, и строго лучше при неоднородных шуме и дрейфе."
  tags:
    "federated learning": "федеративное обучение"
    "non-stationary optimization": "нестационарная оптимизация"
    "distribution drift": "дрейф распределения"
  authors:
    "Yuriy Dorn": "Юрий Дорн"
    "Dmitrii Vishovan": "Дмитрий Вишован"
    "Kirill Novoselov": "Кирилл Новосёлов"
    "Ilya Kuruzov": "Илья Курузов"
    "Darina Dvinskikh": "Дарина Двинских"
    "Alexander Gasnikov": "Александр Гасников"
  body: |
    Мы изучаем федеративное обучение на непрерывно поступающих данных: каждый клиент выбирает выборки из своего распределения, эти распределения со временем дрейфуют, а сервер должен отслеживать минимизатор взвешенной средней функции потерь клиентов. Клиенты не похожи друг на друга: они собирают данные с разной скоростью, с разным шумом и меняются с разной скоростью. Главный вопрос — сколько истории должен хранить каждый из них? Единое общее окно должно обслуживать всех клиентов сразу, и поэтому быстро меняющийся клиент вынужден нести выборочный шум медленного, почти стационарного клиента.

    Мы даём каждому клиенту собственную память, размер которой определяется его шумом, интенсивностью поступления данных и дрейфом, и обновляем её с помощью перезапускаемого ускоренного метода, стартующего из общей точки. Тогда ошибка отслеживания ограничена величиной

    $$
    R\left(\sum_m w_m^{3/2}\,\sigma_m\sqrt{\gamma_m/\lambda_m}\right)^{2/3},
    $$

    для клиентов с весом $w_m$, шумом $\sigma_m$, интенсивностью поступления данных $\lambda_m$ и скоростью дрейфа $\gamma_m$ на области диаметра $R$. Эта оценка никогда не хуже той, которую может достичь любое общее окно, и строго лучше, когда шум и дрейф распределены между клиентами неравномерно.

    Нижняя оценка, которая помещает разные группы клиентов на разные «часы дрейфа», показывает, что именно эта величина является правильной. Две оценки совпадают с точностью до константы, когда клиенты занимают ограниченное число масштабов обновления, а в общем случае различаются лишь корнем шестой степени из числа масштабов. Эксперименты показывают, что выигрыш обусловлен памятью, а не решателем: он сохраняется для ускоренных, стохастических градиентных и одношаговых методов, а также по сравнению с отдельно настроенной базовой линией с общим объёмом памяти.
---

We study federated learning from continuously arriving data: each client samples from its own distribution, these distributions drift over time, and the server must track the minimizer of the clients' weighted average loss. Clients are not alike as they collect data at different rates, with different noise, and change at different speeds. The main question is how much history should each one keep? A single shared window must serve every client at once, and so makes a fast-changing client carry the sampling noise of a slow, nearly stationary one.

We give each client a memory of its own, sized to that client's noise, arrival rate, and drift, and refresh it by a restarted accelerated method that starts from a common point. The tracking error is then bounded by

$$
R\left(\sum_m w_m^{3/2}\,\sigma_m\sqrt{\gamma_m/\lambda_m}\right)^{2/3},
$$

for clients with weight $w_m$, noise $\sigma_m$, arrival rate $\lambda_m$, and drift rate $\gamma_m$ on a domain of diameter $R$. This is never worse than what any common window can achieve, and strictly better whenever noise and drift are spread unevenly across clients.

A lower bound that puts different groups of clients on different drift clocks shows this quantity is the right one. The two bounds agree up to a constant whenever the clients occupy boundedly many refresh scales, and in general differ only by the sixth root of the number of scales. Experiments show the gain comes from the memory rather than from the solver: it persists across accelerated, stochastic-gradient, and one-step methods, and against a separately tuned common-memory baseline.
