# Архитектура (HLD)

![HLD-диаграмма HabitBot](https://www.plantuml.com/plantuml/png/TLPVRzjK57_tfpWg3xIYILgwigq2jBHhLCG6OUdW9T9q4zycPewlPJkB2fhKTKpRL50tj2Sa69DuHjdQjLd_f1AVuFehy4du7L_RJKBNAAvzxZc_ypj_pd6kXP48ecx7fRPhMn_IccWuqRAAwD-j5xHsupfDhpcjTk66l2TTkYv3f-NDp59JTNpbIIygw7qzq7sz5s_XUe9F7o3wJ_rMd-BeRRorHEqeyiEbKgdNwnLzLtZihGY4KlPGuYyHW8xrW2WJKo7olHRPgXcMGAxeGsPPaHEvSfocxiTRyICzYBVXzYZUZXyo6z9ls3yEJY7UqqDAv4E8J-DTcaPmCvOLtdKyNmIYGs5RsAhdmEE6S4CvScBB3T5reuhoegz4Hr8vS8HxyNdD-K7I_CBv8PG3rLjHhWheWyNaR-HGD2CLrA9DH2HwCbITKRU1R4R2Q-7iHujeMJJljWBLzUmKh7AvShMomYSgi6MGIg-Ko_ChyzRz4PoyM1VZh5wfp5LM9t4kbJ-fb1V7S6mHYOO8tqUdKhcqEZS9ip9tfVpnwZWTLtNjzr1PhLnU_H-LnUMhvSLbO5Ykt8WeKXIW9IEo7SwGepmBBVSP_v5-nlNNGvHznuYi9CKqfL-YyiVnp_emwO0-zme_rxtfIY0bbQWQg9af4Y7T3cMGcpr35v-WCq_HNW_YRMuiuo1HBTiTPzJzhznhyHDkCBIOFjF7h1x_n0Oy6xGkNTdYB1Xo9XTJcNIAqt9UBxZ_ZKU2XodUpcr1kUpPWN9ii7Q-hb6fxc4oxqRAX-0xsJ1XhBTMN0SeuuWv0HwUSlKBLkLxtBv7iIesEv24AIWUkHHvoByZmYU8B7vWCWIo7AY9xxo5fxwjrcZwTgEBqPvbPOoc6L3CAI-ClsPCzBa9rmmwl1I6-e1pm9aud_pfwcRKLXuj5EVdPqauAc6xaCACnNBT2NqHDTioe8_efcFRhko9G8R8PCBa0PFdWZtNBsOfSRW7mPPf5UDujkxfirJ4t8yGP2BeC_y18V8-qqMn-wO0x7MIoPhmu3o0vsJlqZ-7rEQ0GhuB9Bh9pawDBEmsmcRW-Dpd_2ouunBu36hIXNwLvfRBiKFJ-ZNe7o88n5d8OcFwCoOYFBo9T-B740tOWnuYb1DeRxE4GpFLWjwWxd69kQTDiGrGOdK6u7rS8MTPGh4cWtjEKqvIv64yDdar2OsVCX3tTRM6AjbTn6Loc3nU4267yOxWS9XCvKCuHZcEMCAuf_6EFW5UxPiRPHSGdKq3Tqlw2cZtySstsLHLXL4haD2jUzqG6Hsl2ioRM5ueYcycmTGbutddUzK8JRsNns1lITin7MP8uhgRzh1vQPfQSFnKgTrC2RBHn0xWb-cXgIdiXsn_X7zdanqANyr0UMXnltN7xdRyMPfRM9gRCyYyRBl-sEY-P7iKdYanjbbT_6XAdZVH-BRIVtyfmb30NRxWdki3pZcNv2mdzSxy033kiJPo-p_GacptE0qdVWGR4yGn73w5gBR0yA_ZNxYNWBapIvUHDkQetwMjiP01tiPqTEGjrL0HMvq055XcJIUhUyzOt5IUWwq-ae5NwBrT97UGHiYhdmg5p_FbIKicsIS9ltsa0hgGCF4pdWyhUGLCsfG4IwrSmiTcoUAG6mAVrnneGdHtJD7iM7OypFAh-_nsigmKWfLukR1E7phxd1HKOGVHhwslLsip5X-pNhubSebfCPYYvwpib0_EfpKPkZ4Hr96fBTxjyMxT0slsosaPy7qQHQuDKpDgV35qbm612KknSv4-XFL-Xf17-6cnc3DdBLv9l7OH8xyyq3blEIkZwWOOkXTpiqnMsN6QtNoPS_wo2Seo3ia1y8rHiJXIlR3RH8ZXHjUza-u3opApbKULpT-87DqAUVP3LR-fU_EKDFqX4iiHFJJhrafxTBJ6RIdSg5r8zX0Oya0SS2jYJ1R9X6bPrwG7b-v_)

**PlantUML-скрипт:** [docs/hld.puml](https://github.com/ay1nesk/project/blob/main/docs/hld.puml)


Пользователь и администратор общаются с ботом через обычное приложение Telegram. Telegram передаёт их сообщения нашему боту на сервер. Бот обрабатывает сообщение, сохраняет данные в базу и отправляет ответ обратно через Telegram.

## Компоненты

| Компонент | Что делает |
|---|---|
| **Dispatcher** | Принимает сообщения от Telegram и решает, какой обработчик их обработает |
| **Handlers** | Обработчики команд: `/start`, привычки, напоминания, статистика, подписка, админка |
| **Сервисы** | Логика бота: создать привычку, посчитать серию, проверить лимит тарифа |
| **Планировщик** | Вовремя отправляет напоминания |
| **PostgreSQL** | База данных: пользователи, привычки, отметки, платежи |
| **Резервное копирование** | Раз в сутки сохраняет копию базы в облако |

## Внешние сервисы

| Сервис | Зачем |
|---|---|
| **Telegram Bot API** | Передаёт сообщения между пользователем и ботом |
| **Telegram Payments + ЮKassa** | Принимают оплату подписки Pro. Данные карты бот не видит |
| **Облачное хранилище S3** | Хранит резервные копии базы |
| **UptimeRobot** | Каждые 5 минут проверяет, что бот работает |

## Стек

Python 3.11, aiogram 3, APScheduler, SQLAlchemy, PostgreSQL, Redis, VPS.
