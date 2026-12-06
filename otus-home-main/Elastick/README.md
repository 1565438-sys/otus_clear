1. Сгенерировал api-key в elasticsearch
    curl -k -u elastic:"***************" -X POST "https://localhost:9200/_security/api_key" -H "Content-Type: application/json" -d '{"name": "filebeat-nginx-key"}'
2. Настроил подключение felebeate к elasticksearch по api-key
3. Загрузил индексы filebeate в elasticsearch
    sudo filebeat setup
4. Включил модули nginx и mysql
     sudo filebeat modules enable mysql
     sudo filebeat modules enable nginx
5. Внёс в них уточнение по файлам логов, которые надо читать
6. Добавил input для сбора логов из php.fm
