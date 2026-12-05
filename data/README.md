# Hotel Booking Demand: бронирования двух отелей

## Контекст

Гостиничная группа владеет двумя отелями в Португалии: курортным (Resort Hotel) и
городским (City Hotel). Значительная часть броней отменяется, и номера остаются пустыми.
Коммерческий директор хочет понять, откуда приходят отмены, сколько денег они стоят и
стоит ли менять правила предоплаты.

Вы - аналитик группы. В вашем распоряжении выгрузка броней с заездами с июля 2015 по
август 2017 года.

## Данные

`data/hotel_bookings.csv` - одна строка на бронь. Основные колонки:

| Колонка | Что означает |
|---|---|
| `hotel` | отель: Resort Hotel или City Hotel |
| `is_canceled` | бронь отменена (1) или нет (0) |
| `lead_time` | сколько дней прошло от бронирования до даты заезда |
| `arrival_date_year`, `arrival_date_month`, `arrival_date_day_of_month` | дата заезда |
| `stays_in_weekend_nights`, `stays_in_week_nights` | число ночей в выходные и будни |
| `adults`, `children`, `babies` | состав гостей |
| `country` | страна гостя (код ISO) |
| `market_segment`, `distribution_channel` | сегмент рынка и канал продаж (TA - турагент, TO - туроператор) |
| `is_repeated_guest`, `previous_cancellations` | повторный гость, число его прошлых отмен |
| `deposit_type` | предоплата: No Deposit, Non Refund (невозвратная), Refundable (возвратная) |
| `agent`, `company` | id турагента и компании, оформивших бронь |
| `customer_type` | тип клиента: Transient, Contract, Group, Transient-Party |
| `adr` | средняя цена номера за ночь (average daily rate) |
| `reservation_status`, `reservation_status_date` | статус брони и дата его последнего изменения |

Полное описание всех 32 колонок - в статье-источнике (ссылка ниже).

## Обязательные вопросы

1. Найдите сегменты и каналы с наибольшей долей отмен и оцените потерянную выручку.
2. Опишите сезонность средней цены за ночь (ADR) в двух отелях.
3. Предложите политику предоплаты и обоснуйте её.

## Источник

Antonio N., de Almeida A., Nunes L. Hotel booking demand datasets // Data in Brief. 2019.
Vol. 22. P. 41-49. https://doi.org/10.1016/j.dib.2018.11.126. Kaggle
(jessemostipak/hotel-booking-demand), лицензия CC BY 4.0. Для курса данные дополнены и
изменены.
