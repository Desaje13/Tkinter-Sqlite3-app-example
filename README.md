# Запуск
## установка необходимых модулей(при необходимости)
pip install -r order_manager\requirements.txt
## создать/обновить схему и залить демо-данные
python -m order_manager.main --seed
## запустить приложение
python -m order_manager.main
