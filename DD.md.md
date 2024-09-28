# Детальное проектирование (DD)
<html>
<body>
<!--StartFragment--><html>
		<head>
			
			<meta http-equiv="Content-Style-Type" content="text/css">
			<title></title>
			<meta name="Generator" content="Cocoa HTML Writer">
			<meta name="CocoaVersion" content="1894.1">
			<style type="text/css">
				.row > * { display: flex; }
				.header1 {padding: 23px 0px 1px 0px; font-size: 28px; line-height: 32px; letter-spacing: -0.36px; font-weight: 600;}
				.header2 {padding: 15px 0px 1px 0px; font-size: 22px; line-height: 28px; letter-spacing: -0.16px; font-weight: 600;}
				.header3 {padding: 15px 0px 1px 0px; font-size: 17px; line-height: 24px; font-weight: 600;}
				.quote {padding: 7px 0px 7px 0px; font-size: 18px; line-height: 26px; font-style: italic;}
				.paragraph {font-size: 15px; line-height: 24px; letter-spacing: -0.08px; font-weight: 400; word-wrap: break-word;}
				.callout-image { width: 20px; height: 20px; font-size: 16px; line-height: 20px; margin-right: 6px; display: inline-block; }
				.callout-image img { width: 100%; object-fit: cover; }
				a { cursor: pointer; }
				kbd {display: inline; font-family: 'Mono'; line-height: 1.71; background: rgba(247,245,240,0.5); padding: 0px 4px; border-radius: 2px;}
				ul { margin: 0px; }
			</style>
		</head>
		<body><h1 style="padding: 23px 0px 1px 0px; font-size: 28px; line-height: 32px; letter-spacing: -0.36px; font-weight: 600;">Доменные области</h1>
Домен | Субдомены
-- | --
Управление поездками | - Планирование поездок (+auto) - Редактирование и управление поездками - Отслеживание статуса поездок
Управление товарами | - Каталог товаров - Учет запасов - Продажа и добор товаров - Управление "Пакетами" товаров
Финансовые операции | - Обработка платежей - Интеграция с платежными системами - Отчетность и учет выручки
Аккаунты и коммуникация | - Внутренняя коммуникация между проводниками - Управление данными смен - Обмен информацией и уведомлениями
Аналитика и отчетность | - Анализ данных продаж - Создание и отправка отчетов - Мониторинг и оптимизация логистики

</body>
	</html><!--EndFragment-->
</body>
</html>
## Описание компонентов:
1. **Модуль авторизации**:
   - Интерфейс для аутентификации.
   - Ролевое управление доступом.
   - Валидация данных.

2. **Модуль управления поездками**:
   - Функции поиска и назначения поездок.
   - Управление данными о рейсах и вагонах.

3. **Модуль управления товарами**:
   - Поддержка операций добора и учета.
   - Инвентаризация.

## Диаграммы пользовательского пути:
1. **До ввода системы "Чайка":**

![Chaika_User_roadmap](https://github.com/user-attachments/assets/a5b5acf3-e12d-4088-9cfb-dfbbf10100fc)

2. **При использовании системы "Чайка":**

![Chaika_User_roadmap_new](https://github.com/user-attachments/assets/35c53bbb-0bee-43bf-91fc-fbfde45cd078)

