---
title: "Target-Budget Best-Function Identification for Scaling-Law-Guided Model Selection"
authors: ["Yuriy Dorn"]
date: 2026-09-25
venue: "NeurIPS 2026"
tag: "Paper"
type: "paper"
area: "bandits"
tags: ["Best-function identification", "Scaling laws", "Model selection"]
summary: "How should we allocate a limited budget for pilot runs to identify the model configuration with the lowest loss at the target training budget?"
links:
  - { label: "Paper", url: "https://openreview.net/forum?id=RmWbG71zxj" }
  - { label: "NeurIPS program", url: "https://neurips.cc/virtual/2026/loc/paris/poster/152616" }
ru:
  title: "Идентификация наилучшей функции при целевом бюджете для выбора модели по законам масштабирования"
  summary: "Как распределить ограниченный бюджет пробных запусков, чтобы найти конфигурацию модели с наименьшей ошибкой при целевом бюджете обучения?"
  tags:
    "Best-function identification": "идентификация наилучшей функции"
    "Scaling laws": "законы масштабирования"
    "Model selection": "выбор модели"
  links:
    "NeurIPS program": "Программа NeurIPS"
  body: |
    Кривые обучения могут пересекаться, поэтому результаты коротких пробных запусков могут давать другой порядок конфигураций, чем при целевом бюджете. В работе предложена постановка TB-BFI, в которой законы масштабирования позволяют оценивать ошибку при целевом бюджете по результатам пробных запусков. В режиме с заданным уровнем уверенности алгоритм распределяет вычисления с учётом стоимости запусков и останавливается, когда накопленных данных достаточно для статистического подтверждения выбора. В режиме с фиксированным бюджетом алгоритм последовательно отбрасывает кандидатов по прогнозу их ошибки при целевом бюджете.

    Теоретический анализ охватывает степенные законы с общим показателем и рассматривает расширение на совместный закон Чинчиллы для размера модели и объёма данных. В эксперименте с символьным трансформером экстраполяция по отдельной кривой для каждой скорости обучения верно определила лучшую скорость во всех трёх запусках.
---

Learning curves can cross, so pilot runs may rank configurations differently from full runs at the target budget. The paper formulates TB-BFI, a bandit problem that uses scaling laws to estimate each candidate’s loss at that budget. In the fixed-confidence setting, a cost-aware algorithm allocates pilot runs and stops when the evidence supports certifying the best candidate. In the fixed-budget setting, sequential halving eliminates candidates based on their predicted losses at the target budget.

The analysis treats power laws with a shared exponent and extends to joint Chinchilla scaling in model size and data volume. In an experiment with a character-level transformer, extrapolating each learning rate’s curve separately identified the best learning rate in all three runs.
