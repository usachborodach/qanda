# Debug. Что будешь делать если у команды chmod убрали права на исполнение? chmod -x chmod
- альтернативные утилиты (setfacl)
- скопировать права с любого исполняемого файла а содержимое с chmod
```shell
cp --attributes-only /usr/bin/ls ./new_chmod
cat /usr/bin/chmod > ./new_chmod
```
- копировать рсинком с установкой прав
```shell
rsync --chmod=ugo+x /usr/bin/chmod ./new_chmod
```
- python
```shell
python -c "import os;os.chmod('/usr/bin/chmod', 0755)"
```
