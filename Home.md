# Специальные команды git

* Посмотреть веб-адрес удалённого репозитория:
`git remote -v`
* клонировать удалённый репозиторий:
`git clone ssh://gitolite@10.0.17.49/dxycent510.git`
* Когда в удалённом репозитории есть ветка 9999 и мы хотим забрать оттуда её содержимое и переключиться на неё (сделать checkout):
`git checkout -b 9999 origin/9999`
`git checkout -b 9999 refs/remotes/origin/9999`
* Прервать мёрджинг:
`git merge --abort`
* Список последних комитов кратко:
`git log --oneline `
* Список веток в удалённом репозитории:
`git branch -r`
* Мягко отменить последний комит (файлы после этого перейдут в зелёное и красное состояние), команда может быть отклонена git-ом:
`git reset --soft HEAD~1`
* Жёстко отменить последний комит:
`git reset --hard HEAD~1`
* Перевести файл из зелёного состояния в красное:
`git reset HEAD <file>`
* Стратегия слияния "в случае конфликтов принимать ИХ изменения" при слиянии с веткой some_branch:
`git merge --strategy-option theirs some_branch -m "some message"`
* Стратегия слияния "в случае конфликтов принимать НАШИ изменения" при слиянии с веткой some_branch:
`git merge --strategy-option ours some_branch -m "some message"`
* Отфильтровать комиты с помощью опции grep и отформатировать вывод:
`git log --grep=some_word --pretty=format:%H`
* How can I reset or revert a file to a specific revision?
`git checkout c5f567 -- file1/to/restore file2/to/restore`
https://stackoverflow.com/questions/215718/how-can-i-reset-or-revert-a-file-to-a-specific-revision
* Посмотреть комиты данного автора:
`git whatchanged --author="yourAthor" --name-only`
* Посмотреть различия, игнорируя пробелы и отступы:
`git diff --ignore-all-space`
* Спрятать изменения в текущей ветке, чтобы working directory стала чистой, и можно было безопасно переключаться между ветками. Вторая команда - обратная - восстановить спрятанные изменения:
`git stash`
`git stash pop`
* Поменять сообщение последнего комита, если ещё не была выполнена команда push:
`git commit --amend -m "new message"`
* Найти все ветки, где присутствует файл path/to/file.txt:
`git branch --contains $(git log --all --pretty=format:%H -- path/to/file.txt | head -n 1)`
Как это работает:
git log --all --pretty=format:%H -- path/to/file.txt — найдёт все коммиты, где встречается этот файл.
head -n 1 — берёт первый коммит (где он появился).


## Первая настройка git

Чтобы при вызове команды git push origin <branch> на 49-ом сервере выполнялся билд-скрипт, надо учесть замечание, которое выскакивает после комитов, и прописать логин и емейл с помощью команд, указанных в замечании.

Чтобы письма шли не на lamer@email.com, надо отредактировать конфигурационный файл под своим пользователем на сервере гита:
ssh://<ayakovlev>:@10.0.17.49:22/u01/<ayakovlev>/.gitconfig
<pre>
[user]
	name = <Andrew Yakovlev>
	email = <a.yakovlev@mit.ooo>
	mail = <a.yakovlev@mit.ooo>

</pre>

## Где находятся файлы конфигурации гита на локальной машине?

<pre>
C:\Users\<user>\.gitconfig - local settings
C:\Documents and Settings\<user>\.gitconfig - system settings
</pre>