# Лабораторная работа №8. Конфигурация приложения

## Цель
Освоить расширенные возможности конфигурации Compose.

## Ход работы

1. Работа выполняется в ветке work/lab08:
![branch_switch](./images/08_01.png)

2. Вынесите параметры в .env.example и .env.
![env_file](./images/08_02.png)

3. Настройте healthcheck для MariaDB:
![healthcheck](./images/08_03.png)

4. Настройте depends_on с условием готовности:
![depends_on](./images/08_04.png)

5. Разделите сети frontend и backend:

- nginx — в frontend и backend;
- backend — только в backend;
- MariaDB — только в backend.

![networks](./images/08_05.png)

6. Убедитесь, что MariaDB не публикует порт на хост.
![host_port](./images/08_06.png)

7. Добавьте новый параметр конфигурации или измените проверку готовности.
![config](./images/08_03.png)

8. Ограничьте ресурсы контейнеров;
![resource_limits](./images/08_07.png)

9. Настройте ротацию журналов.
![journal_logs](./images/08_08.png)
![journal_logs2](./images/08_09.png)