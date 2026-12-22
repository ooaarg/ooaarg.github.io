---
title: "Avoiding Bias in Clipped SGD for Overparameterized Models under Generalized Smoothness"
authors: ["Aleksandr Lobanov", "Anastasia Koloskova"]
date: 2026-11-15
venue: "ICLR 2027"
tag: "Paper"
type: "paper"
area: "optimization"
tags:
  ["Clipped SGD", "Normalized SGD", "Overparameterized Models", "Generalized Smoothness"]
arxiv: "2605.14800"
pdf: "https://openreview.net/pdf?id=4FAkAchbvr"
links:
  - { label: "Paper", url: "https://openreview.net/forum?id=4FAkAchbvr" }
summary: "Under overparameterization and a mild batch-size condition, clipped and normalized SGD avoid the bias usually introduced by clipping and converge at the same rate as their deterministic counterparts under $(L_0,L_1)$-smoothness."
ru:
  title: "Избегая смещения в клиппированном SGD для перепараметризованных моделей при обобщённой гладкости"
  summary: "В условиях перепараметризации и мягкого ограничения на размер батча клиппированный и нормализованный SGD не страдают от смещения, обычно вносимого клиппированием, и сходятся с той же скоростью, что и их детерминированные аналоги, при $(L_0,L_1)$-гладкости."
  tags:
    "Clipped SGD": "клиппированный SGD"
    "Normalized SGD": "нормализованный SGD"
    "Overparameterized Models": "перепараметризованные модели"
    "Generalized Smoothness": "обобщённая гладкость"
  authors:
    "Aleksandr Lobanov": "Александр Лобанов"
    "Anastasia Koloskova": "Анастасия Колоскова"
  body: |
    Современное машинное обучение во многом опирается на сложные перепараметризованные архитектуры, способные интерполировать данные и достигать нулевой ошибки на обучении. Для таких моделей мы исследуем свойства сходимости двух популярных модификаций стандартного SGD: клиппированного SGD и нормализованного SGD. Мы показываем, что при перепараметризации и мягком предположении о размере батча клиппированный и нормализованный SGD не страдают от смещения, обычно вносимого клиппированием, и фактически сходятся с той же скоростью, что и их детерминированные аналоги. Это даёт строгое теоретическое обоснование эмпирической эффективности методов клиппирования градиента. В анализе мы используем условие $(L_0,L_1)$-гладкости, при котором получаем оценки скорости сходимости, улучшающие лучшие известные результаты предыдущих работ. Кроме того, мы распространяем анализ на отдельные сложные режимы, включая шум с тяжёлыми хвостами, $(H_0,H_1)$-гладкость (которая строго слабее стандартных предположений в литературе по оптимизации) и детерминированный режим.
---

Modern machine learning is dominated by complex, overparameterized architectures capable of interpolating data and achieving zero training loss. For such models, we investigate the convergence properties of two popular modifications to standard SGD: clipped SGD and normalized SGD. We show that under overparameterization and a mild assumption on batch size, both clipped and normalized SGD do not suffer from the bias typically introduced by clipping, converging effectively at the same rate as their deterministic counterparts. This provides a rigorous theoretical justification for the empirical success of gradient clipping methods. In our analysis, we employ the $(L_0,L_1)$-smoothness condition, under which we obtain convergence rates that improve upon the best known results in prior work. Furthermore, we extend our analysis to specific challenging regimes, including heavy-tailed noise, $(H_0,H_1)$-smoothness (which is strictly weaker than standard assumptions in optimization literature) and the deterministic regime.
