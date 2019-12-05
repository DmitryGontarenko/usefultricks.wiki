touch [file_name] - create some file  
ls - see all file  
mkdir [dir_name] - создать директорию  
clear - очистить консоль  
git add *.txt - добавятся все файлы с данным расширением  
git add file*.txt  

git rm [file_name] - удаляем файл (он будет уже готов для коммита)  
git mv [old_name] [new_name] - меняем имя файла (будет добавлен для коммита)  

git merge [branch_name]  
git log --oneline --graph --decorate --all -10 - просмотреть историю последних 10 коммитов (в сокращенном виде)  
git pull = git fetch + git merge  

git branch - просмотр всех существующих веток в репозитории  
	git branch -v - просмотр существующих веток и их последнии коммиты  
git branch [branch_name] - создание новой ветки  
git chekcout [branch_name] - переключиться на созданную ветку  
!!!При создании новой ветки через консоль, в репозитории (на сайте) она появится только после пуша  
git branch -m [branch_name] - переименовать ветку  
git cheсkout -b [branch_name] - создать новую ветку и переключиться на нее  
git checkout [commit_number] - переключиться существующий коммит по его номеру (HEAD переместится, от него можно создать новую ветку)  
git branch -d [branch_name] - удалить ветку  
git checkout -b [branch_name] [exist_branch] - создать новую ветку, переключиться на нее и подтянуть изменения из уже существующей ветки  

git checkout -- [file_name]/. - откатить измнения в уже отслеживаемом файле (до того как мы их добавили)  
git reset [file_name]/. - исключить файл (после добавления add)  
git reset --soft HEAD^1 - откатить коммит на 1 назад (все измененные/добавленные файлы ранее сохранятся)  
git reset --hard HEAD^1 - откатить коммит на 1 назад с удалением всех внесенных изменений  
git reset [hash_commits] - откатить изменения на выбранные коммиты  
!!!Если коммит был сделан не в ту ветку - создаем новую ветку на основе текущей и переходим в нее. Далее откатываем первую ветку (reset --hard HEAD^1)  

`git stash` - кладем измененные файлы в копилку  
`git stash apply` - восстаналивается последний stash  
git stash list - просмотр всех добавленных файлов  
git stash pop stash@{0} - восстанавливает файл и удаляет его из stash  
git stash drop stash@{0} - удаляет выбранный stash  
git stash clear - удаляет все записи stash  

git revert -n [hash_commit] - удалить выбранный коммит из ветки (-n не коммитить)  

если файл `.gitignore` создан, но файлы уже проиндексированы, то можно убрать их из версионного контроля командой:  
`git rm --cached readme.txt` - для файла  
`git rm --cached target\*` - для директории    

Если отправлена команда `git commit` без параметров, выйти из открывшегося окна можно командой:  
`Escape :wq Enter`   

Команда `git cherry-pick <commit>`  позволяет забрать один коммит из другой ветки и вставить его в текущую. В качестве параметра передаётся идентификатор коммита в другой ветке.  
Пример:  
```
git cherry-pick 3ea6207fe84
```
Мы берем один коммит с идентификатором `3ea6207fe84` из той ветки, в которой он был сделан, и изменения этого коммита будут добавлены в текущую ветку как новый коммит.  

Проверить:
```
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/DmitryGontarenko/flowershop.git
git push -u origin master
```