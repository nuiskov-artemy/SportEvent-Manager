# Практическое выполнение Git — SportEvent Manager

Выполнять команды из терминала в каталоге `SportEvent-Manager`.

## 1. Первичная настройка
```bash
git --version
git config --global user.name "Ваше имя и фамилия"
git config --global user.email "почта, указанная в GitHub"
git config --list
```

## 2. Создание локального репозитория и первый коммит
```bash
git init
git status
git add .
git status
git commit -m "Initial project structure"
git log --oneline
```

## 3. Демонстрация ветки
```bash
git switch -c feature/participants
```
Внесите небольшое реальное изменение, например дополните описание модуля участников в `README.md`, затем:
```bash
git status
git add README.md
git commit -m "Add participant module description"
git log --oneline --graph --all
```

## 4. Демонстрация git stash
Сначала внесите ещё одно небольшое незакоммиченное изменение в README.md и сохраните файл. Затем:
```bash
git status
git stash push -m "temporary README change"
git stash list
git status
git stash pop
git status
```
Если рабочая директория чистая, `git stash` ничего не сохранит — предварительно измените файл.

## 5. Публикация на GitHub
На GitHub создайте новый репозиторий `SportEvent-Manager`, выберите `Public`. Если локальный проект уже содержит README.md, не добавляйте на GitHub отдельный README при создании пустого репозитория.
Скопируйте HTTPS URL своего репозитория и выполните:
```bash
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/SportEvent-Manager.git
git remote -v
git push -u origin main
git push -u origin feature/participants
```

## 6. Демонстрация clone
Перейдите в родительский каталог проекта или используйте другой каталог:
```bash
cd ..
git clone https://github.com/ВАШ_ЛОГИН/SportEvent-Manager.git SportEvent-Manager-clone
```

## 7. Демонстрация fetch и pull
Чтобы получить новое удалённое изменение, сначала добавьте небольшой комментарий в README через веб-интерфейс GitHub и сохраните его коммитом. Затем в исходной локальной папке:
```bash
git fetch origin
git log --oneline --all --graph
git pull origin main
git status
```
`fetch` только загружает сведения и объекты удалённой истории; `pull` получает изменения и интегрирует их в текущую ветку.

## 8. Что зафиксировать скриншотами
1. Git установлен: `git --version`.
2. Настройки автора: `git config --list` (не показывать личные токены/секреты).
3. `git init`, `git status`, `git add`, первый `git commit`.
4. Созданная ветка и история коммитов.
5. `git stash list` и восстановление `git stash pop`.
6. Публичная страница GitHub, на которой видны имя и статус Public.
7. `git remote -v` и успешный `git push`.
8. Успешный `git clone`.
9. `git fetch`, затем `git pull` после реального удалённого изменения.

Важно: не подменяйте реальные скриншоты макетами. В отчёт вставляются снимки, полученные на вашем компьютере и в вашей учётной записи GitHub.
