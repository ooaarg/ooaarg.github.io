---
title: "Certifiable robust optimization for crowdsourced Bluetooth Low Energy localization"
authors: ["Yuriy Dorn"]
date: 2026-11-26
venue: "Results in Control and Optimization"
tag: "Journal"
type: "paper"
area: "optimization"
tags:
  [
    "robust optimization",
    "distributionally robust optimization",
    "Bluetooth Low Energy localization",
    "second-order cone programming",
    "RANSAC",
  ]
doi: "10.1016/j.rico.2026.100887"
links:
  - { label: "Code", url: "https://zenodo.org/records/23435834" }
summary: "Passive crowdsourced Bluetooth Low Energy localization combines uncertain reporter positions, noisy RSSI ranges, and gross corruption. We derive certifiable robust models, Wasserstein DRO, and robust IRLS/Range-RANSAC, testing them on synthetic and public measured-RSSI data."
ru:
  title: "Сертифицируемая робастная оптимизация для краудсорсинговой локализации по Bluetooth Low Energy"
  summary: "Пассивная краудсорсинговая локализация по Bluetooth Low Energy объединяет неопределённые позиции репортёров, зашумлённые дальности по RSSI и грубые выбросы. Мы строим сертифицируемые робастные модели, DRO Вассерштейна и робастные IRLS/Range-RANSAC и проверяем их на синтетических и публичных данных измеренных RSSI."
  tags:
    "robust optimization": "устойчивая оптимизация"
    "distributionally robust optimization": "распределённо-робастная оптимизация"
    "Bluetooth Low Energy localization": "локализация по Bluetooth Low Energy"
    "second-order cone programming": "коническое программирование второго порядка"
  links:
    "Code": "Код"
  body: |
    Пассивная краудсорсинговая локализация по Bluetooth Low Energy (BLE) объединяет неопределённые координаты репортёров, нелинейные дальности, выводимые из уровня принимаемого сигнала (RSSI), и грубые искажения. Мы разделяем эти эффекты с помощью взаимодополняющих моделей оптимизации, робастного оценивания и вывода. Для изотропных шаров возможных позиций репортёров и ограниченных интервалов дальностей мы выводим точный невыпуклый наихудший эпиграф шарнирной функции, консервативную программу второго порядка (SOCP) с сертификатом невязки в возвращённой точке и защищённую последовательную внутреннюю аппроксимацию. Для распределённо-робастной оптимизации Вассерштейна (DRO) с метками репортёров каждая нелинейная внутренняя задача максимизации имеет точное кусочно-радиальное решение; невыпуклой остаётся только внешняя задача локализации. Робастный итеративно перевзвешенный метод наименьших квадратов и Range-RANSAC работают с грубыми невязками. Гауссовы эллипсы требуют правильно центрированных уравнений, известной калибровки, экзогенных весов и идентифицируемых фиксированных схем; они не проверены для практического пайплайна или пайплайна на публичных данных. Расширение с раздельной калибровкой даёт маргинальное покрытие дальностей при обменности, а зависящая от геометрии оценка устойчивости связывает невязки с локальной ошибкой позиции. Синтетические эксперименты подтверждают сертификаты возвращённой точки и показывают, что порядок методов по точности зависит от геометрии и искажений. Парные абляции и тесты с разными стартовыми точками исследуют выбор меры неопределённости и чувствительность к локальному решателю. Отдельное публичное исследование измеренных RSSI использует разнородные телефоны, размеченные позиции и непересекающиеся подмножества калибровки и теста. Наблюдаемое покрытие дальностей ниже номинального при сдвиге распространения, тогда как широкие интервалы оставляют практические оптимумы SOCP плоскими и выявляют зависимость от выбора центроида при разрешении равенства. Эти наблюдения разделяют сертификацию невязок, статистическую калибровку и идентификацию позиции. Три дополнительных публичных набора данных поддерживают лишь предварительную агрегацию прямых позиций. Данные по измеренным RSSI охватывают статическую локализацию с известными калиброванными устройствами; неконтролируемое развёртывание в мобильной толпе остаётся непроверенным.
---

Passive crowdsourced Bluetooth Low Energy (BLE) localization combines uncertain reporter coordinates, nonlinear ranges inferred from received signal strength indicator (RSSI), and gross corruption. We separate these effects through complementary optimization, robust-estimation, and inference models. For isotropic reporter-position balls and bounded range intervals, we derive an exact non-convex worst-case hinge epigraph, a conservative second-order cone program (SOCP) with a returned-point residual certificate, and a guarded sequential inner approximation. For reporter-tagged Wasserstein distributionally robust optimization (DRO), every nonlinear inner maximization has an exact piecewise radial solution; only the outer localization remains non-convex. Robust iteratively reweighted least squares and Range-RANSAC address gross residuals. Gaussian ellipses require correctly centered equations, known calibration, exogenous weights, and identifiable fixed layouts; they are not validated for the practical or public-data pipeline. A split-calibration extension gives marginal range coverage under exchangeability, while a geometry-dependent stability bound relates residuals to local position error. Synthetic experiments verify returned-point certificates and show that accuracy rankings depend on geometry and corruption. Paired ablations and diverse-start tests examine uncertainty choices and local-solver sensitivity. A separate public measured-RSSI study uses heterogeneous phones, surveyed positions and disjoint calibration/test subsets. Observed range coverage is below nominal under propagation shift, while wide intervals leave practical SOCP optima flat and expose reliance on its centroid tie-break. These observations separate residual certification from statistical calibration and position identification. Three additional public traces support only exploratory direct-position aggregation. The measured-RSSI evidence covers static localization with known calibrated devices; uncontrolled mobile-crowd deployment remains unverified.
