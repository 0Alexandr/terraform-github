# terraform-github

Учебный проект практической работы № 13. Terraform описывает публичный репозиторий GitHub `devops-terraform-lab`: сам репозиторий, защиту ветки `main`, приглашение коллаборатора и webhook.

Токен, файл `terraform.tfvars`, состояние и сохранённые планы в Git не входят.

## Как применить

1. Скопируйте пример переменных и подставьте свои значения:

```bash
cp terraform.tfvars.example terraform.tfvars
```

2. Задайте персональный токен classic с областью `public_repo` в текущем терминале. Не записывайте токен в файлы и историю команд. Для чтения правила защиты ветки через провайдер GitHub 6.7.x OAuth-токену также нужны области `read:org` или `read:discussion`.

```bash
umask 077
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
```

3. Для новой инфраструктуры имя репозитория должно быть свободно. Для уже созданной нужен исходный `terraform.tfstate` либо импорт объектов. Клонирование этого Git-репозитория состояние Terraform не восстанавливает.

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform apply lab.tfplan
```

Провайдер в конфигурации закреплён на версии 6.7.5. Версия 6.7.2 из методички не проходит `terraform validate`: схема `github_actions_secret` содержит ошибку `destroy_on_drift` (issue провайдера № 2839).

Webhook в текущей конфигурации выключен (`active = false`), события — `issues` и `pull_request`.
