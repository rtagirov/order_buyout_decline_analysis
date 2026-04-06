# Анализ снижения выкупа заказов (English version below)

## Описание проекта

Проект посвящён анализу снижения метрики выкупа заказов между двумя периодами: январь–март 2025 (baseline) и апрель–июнь 2025 (drop).

Цель — выявить ключевые драйверы падения и локализовать проблему до конкретных операционных сегментов.

---

## Задача

- определить, насколько снизился выкуп  
- разложить падение на вклад отдельных сегментов  
- выявить ключевые проблемные зоны  
- предложить бизнес-интерпретацию и действия  

---

## Данные

Анализ выполнен на уровне заказов с использованием следующих признаков:

- дата заказа  
- ценовой сегмент (price_bin)  
- тип доставки (type_delivery)  
- регион получателя (recipient_region)  
- факт выкупа (ds_status)  

Дополнительно:
- регионы агрегированы в top-10 + other  
- ценовые сегменты включают low, core и др.  

---

## Подход

Анализ построен через декомпозицию изменения метрики:

- рассчитывается глобальное падение выкупа  
- для каждого сегмента считается вклад в это изменение  
- выполняется drill-down до комбинаций сегментов (region × delivery × price)  

Ключевой принцип:
вклад сегментов суммируется в общее изменение метрики

---

## Ключевые выводы

- Падение выкупа сконцентрировано в двух сегментах:
  - low (< 10 000)  
  - core (14 000–17 000)  

- Выделены два независимых источника проблемы:
  - **PVZ в регионах (other) — массовый эффект**
Courier в Московской области — локальный эффекткт**

- Падение наблюдается во всех сегментах независимо от изменения их долей  

---

## Бизнес-инсайт

Падение выкупа вызвано не изменением структуры заказов, а ухудшением качества доставки.

Основные проблемы:
- перегруз PVZ в регионах  
- перегруз courier в Московской области  

Ценовые сегменты low и core усиливают эффект из-за чувствительности и объёма.

Вывод: система доставки не справилась с ростом нагрузки, что привело к системному снижению выкупа

# Order Buyout Decline Analysis

## Project Overview

This project analyzes the decline in the order buyout rate between two periods: January–March 2025 (baseline) and April–June 2025 (drop).

The goal is to identify the key drivers of the decline and localize the issue to specific operational segments.

---

## Objective

- quantify the buyout decline  
- decompose the change into segment contributions  
- identify key problem areas  
- provide business interpretation and actions  

---

## Data

The analysis is performed at the order level using the following features:

- order date  
- price segment (price_bin)  
- delivery type (type_delivery)  
- recipient region (recipient_region)  
- buyout flag (ds_status)  

Additional preprocessing:
- regions grouped into top-10 + other  
- price segments include low, core, etc.  

---

## Approach

The analysis is based on metric decomposition:

- calculate global buyout decline  
- compute contribution of each segment  
- perform drill-down into segment combinations (region × delivery × price)  

Key principle:
segment contributions sum up to the total metric change

---

## Key Findings

- The buyout decline is concentrated in two price segments:
  - low (< 10,000)  
  - core (14,000–17,000)  

- Two independent problem clusters were identified:
  - **PVZ in other regions — large-scale issue**
Courier in Moscow Region — localized issueue**

- Buyout decreases across all segments regardless of share changes  

---

## Business Insight

The decline in buyout is driven by deterioration in delivery quality rather than changes in demand structure.

Key issues:
- overloaded PVZ in regional long-tail markets  
- overloaded courier delivery in Moscow Region  

Price segments low and core amplify the effect due to sensitivity and volume.

Conclusion: the delivery system failed to scale with increased load, leading to a systemic decline in buyout
