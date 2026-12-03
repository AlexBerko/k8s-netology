### Сетевые политики в K8s

В рамках выполнения задания были созданы манифесты, эмулирующие веб-приложение:
- frontend: [Deployment](deployment-frontend.yaml) и [Service](service-frontend.yaml)
- backend: [Deployment](deployment-backend.yaml) и [Service](service-backend.yaml)
- cache: [Deployment](deployment-cache.yaml) и [Service](service-cache.yaml)

Необходимо реализовать сетевые политики в соответствие с заданием:
```
Создать политики, чтобы обеспечить доступ frontend -> backend -> cache. Другие виды подключений должны быть запрещены.
```

В качестве сетевого плагина в кластере k8s используется calico. Он установился автоматически при развертывании через kubespray:

![скрин](images/1.png)




В соответствие с заданием, опишем необходимые правила для политик:

1) Для frontend:
    - Ingress
        - разрешен входящий трафик из любого пода и любого namespace
    - Egress:
        - разрешен исходящий трафик к подам с лейблом backend к портам 8080 в namespace App (берется тот же namespace, что и для самой политики, т.к. явно не указываем namespaceSelector)
        - разрешен исходящий трафик к DNS внутри кластера

2) Для backend:
    - Ingress:
        - разрешен входящий трафик только от подов c лейблом frontend к портам 8080 в namespace App
    - Egress:
        - разрешен исходящий трафик к подам с лейблом cache к портам 8080 в namespace App
        - разрешен исходящий трафик к DNS внутри кластера

3) Для cache:
    - Ingress:
        - разрешен входящий трафик только от подов c лейблом backend к портам 8080 в namespace App
    - Egress:
        - исходящий трафик полностью запрещен


Описанные правила были перенесены в [манифест k8s](policy.yaml):

![скрин](images/2.png)




Проверим правильность политики. При проверке поставил таймаут 60 с.

Для frontend видим, что запрос отправляется к backend через доменное имя и через IP:port, но к cache доступа нет:

![скрин](images/3.png)

Для backend видим, что запрос отправляется к cache через доменное имя и через IP:port, но к frontend доступа нет:

![скрин](images/4.png)

Для cache видим, что запрос не отправляется ни к frontend, ни к backend:

![скрин](images/5.png)