# Terraform GitHub Lab

Проект декларативного управления ресурсами GitHub с помощью Terraform.

## Управляемые ресурсы

- Публичный репозиторий GitHub.
- Правило защиты ветки main.
- Коллаборатор с правом записи.
- Webhook для событий issues и pull_request.

## Подготовка

Требуется Terraform версии 1.6 или новее.

Скопируйте файл переменных:

    cp terraform.tfvars.example terraform.tfvars

Замените заглушки актуальными значениями.

Создайте персональный токен GitHub (classic) с правами
public_repo и read:org и передайте его через переменную
окружения GITHUB_TOKEN. Не сохраняйте токен в Git.

## Запуск

    terraform init
    terraform fmt
    terraform validate
    terraform plan -out=lab.tfplan
    terraform show lab.tfplan

После проверки плана:

    terraform apply lab.tfplan

Для создания новой инфраструктуры имя репозитория
должно быть свободно.

Для управления существующей инфраструктурой требуется
исходный state или импорт ресурсов. Клонирование
репозитория не восстанавливает состояние Terraform.

Файлы state, планы и terraform.tfvars не публикуются в Git.
