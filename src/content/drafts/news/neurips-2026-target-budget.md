---
title: "Scaling-law-guided model selection at NeurIPS 2026"
date: 2026-12-15
summary: "Yuriy Dorn’s NeurIPS 2026 paper studies how to use small training runs to choose the best model configuration for a larger, fixed compute budget."
href: "https://neurips.cc/virtual/2026/loc/paris/poster/152616"
ru:
  title: "Выбор модели по законам масштабирования на NeurIPS 2026"
  summary: "В статье для NeurIPS 2026 Юрий Дорн исследует, как по коротким пробным запускам выбрать лучшую конфигурацию модели для заданного вычислительного бюджета."
  body: |
    Статья [Юрия Дорна](/ru/about/dorn) *Target-Budget Best-Function Identification for Scaling-Law-Guided Model Selection* вошла в программу постерной сессии NeurIPS 2026 в Париже 11 декабря.

    Как выбрать конфигурацию для дорогостоящего обучения, если можно позволить себе лишь несколько коротких пробных запусков? Кривые обучения могут пересекаться, и конфигурация с наименьшей ошибкой в начале обучения может уступить другой при целевом бюджете. В статье предложены методы на основе законов масштабирования, которые помогают решить, какие пробные запуски провести и как по их результатам оценить ошибку каждой конфигурации при целевом бюджете.

    В эксперименте по выбору скорости обучения символьного трансформера метод с отдельной кривой для каждой скорости выбрал лучший вариант во всех трёх запусках.

    [Статья и обсуждение на OpenReview](https://openreview.net/forum?id=RmWbG71zxj#discussion)
---

[Yuriy Dorn](/en/about/dorn)’s paper *Target-Budget Best-Function Identification for Scaling-Law-Guided Model Selection* was on the NeurIPS 2026 poster program in Paris on December 11.

How do you choose a configuration for an expensive training run when you can afford only a few small trials? Learning curves can cross, so the configuration with the lowest loss early in training can fall behind at the target budget. The paper proposes methods that use scaling laws to decide which pilot runs to conduct and estimate each configuration’s loss at the target budget.

In a learning-rate selection experiment with a character-level transformer, fitting a separate curve for each learning rate picked the best one across all three random seeds.

[Read the paper and discussion on OpenReview](https://openreview.net/forum?id=RmWbG71zxj#discussion)
