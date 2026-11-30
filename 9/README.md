### Установка HA кластера k8s с 3 master node
Для работы кластера в Yandex Cloud были созданы прерываемые ВМ:

![скрин](images/1.png)


Установка кластера через kubespray:
```bash
git clone https://github.com/kubernetes-sigs/kubespray
cd kubespray/
python3 -m venv .venv
sudo apt install python3.12-venv
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp -rfp inventory/sample inventory/mycluster
nano inventory/mycluster/inventory.ini

cat inventory/mycluster/inventory.ini 
# This inventory describe a HA typology with stacked etcd (== same nodes as control plane)
# and 3 worker nodes
# See https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
# for tips on building your # inventory

# Configure 'ip' variable to bind kubernetes services on a different ip than the default iface
# We should set etcd_member_name for etcd cluster. The node that are not etcd members do not need to set the value,
# or can set the empty string value.
[all:vars]
ansible_user=alex

[kube_control_plane]
master1 ansible_host=10.128.0.24  # ip=10.3.0.1 etcd_member_name=etcd1
master2 ansible_host=10.128.0.20  # ip=10.3.0.2 etcd_member_name=etcd2
master3 ansible_host=10.128.0.23  # ip=10.3.0.3 etcd_member_name=etcd3

[etcd:children]
kube_control_plane

[kube_node]
worker1 ansible_host=10.128.0.21  # ip=10.3.0.4
worker2 ansible_host=10.128.0.34  # ip=10.3.0.5
worker3 ansible_host=10.128.0.5  # ip=10.3.0.6
worker4 ansible_host=10.128.0.22


ssh-copy-id alex@master-1
ssh-copy-id alex@master-2
ssh-copy-id alex@master-3
ssh-copy-id alex@worker-1
ssh-copy-id alex@worker-2
ssh-copy-id alex@worker-3
ansible-playbook -i inventory/mycluster/inventory.ini --become --become-user=root cluster.yml
```

После выполнения плейбука (~ 23 минуты) настроим подключение к кластеру:
```bash
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

Получим перечень узлов кластера:

![скрин](images/2.png)
