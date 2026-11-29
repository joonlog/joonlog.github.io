---
title: "Kubespray를 사용한 Kubernetes 클러스터 배포 (자체 관리형 Kubernetes)"
slug: "kubespray-k8s-cluster"
aliases: ["/p/kubespray를-사용한-kubernetes-클러스터-배포-자체-관리형-kubernetes/"]
date: 2025-07-25T09:00:00+09:00
categories: ["Kubernetes", "Deploy"]
tags: ["Kubernetes", "kubespray", "Ansible", "Self-Managed Kubernetes"]
---

https://github.com/kubernetes-sigs/kubespray

- Kubespray를 사용해 설치

    - kubespray 2.27 버전을 사용하여 Kubernetes 1.31버전 클러스터 구성

- 6대로 구성

    - 배포 서버 1EA

        - 도커로 Kubespray를 배포하고, Kubernetes CRI로 containerd를 사용할 거기 때문에 Master Node에서 배포 불가해서 별도의 배포 서버 필요

    - Master Node 3EA

    - Worker Node 2EA

## 사전작업

- 모든 Master, Worker Node에 작업

    ```bash
    # vim 설정
    cat << EOF >> ~/.bashrc
    alias vi='/usr/bin/vim'
    EOF

    cat << EOF >> ~/.vimrc
    syntax on
    autocmd FileType yaml setlocal ai nu ts=2 sw=2 et
    autocmd Filetype python setlocal ai nu ts=2 sw=2 et
    EOF

    . ~/.bashrc

    # DNS 서버가 없으므로 /etc/hosts 파일 사용
    cat << EOF >> /etc/hosts
    172.27.1.9    master.k8s.com  master1
    172.27.0.242  master2.k8s.com master2
    172.27.0.240  master3.k8s.com master3
    172.27.0.182  node1.k8s.com   node1
    172.27.1.35   node2.k8s.com   node2
    EOF

    # cri 전부 제거
    for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo dnf remove $pkg -y; done
    ```

## Kubespary 설정

- 배포 서버에 작업

    ```bash
    # ssh 배포
    ssh-keygen
    ssh-copy-id master1
    ssh-copy-id master2
    ssh-copy-id master3
    ssh-copy-id node1
    ssh-copy-id node2

    yum -y install git
    # kubespray 다운로드
    cd
    git clone https://github.com/kubernetes-sigs/kubespray

    for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo dnf remove $pkg -y; done
    dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
    dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin
    usermod -a -G docker root
    ```

### inventory.ini 수정

- inventory/sample/inventory.ini

    ```yaml
    [kube_control_plane]
    master1 ansible_host=172.27.1.9   ip=172.27.1.9   etcd_member_name=etcd1
    master2 ansible_host=172.27.0.242 ip=172.27.0.242 etcd_member_name=etcd2
    master3 ansible_host=172.27.0.240 ip=172.27.0.240 etcd_member_name=etcd3

    [etcd:children]
    kube_control_plane

    [kube_node]
    node1   ansible_host=172.27.0.182 ip=172.27.0.182
    node2   ansible_host=172.27.1.35  ip=172.27.1.35

    [k8s_cluster:children]
    kube_control_plane
    kube_node
    ```

## Kubernetes 설치

- kubespray 2.27 버그

    - 파일 안의 설정은 kube_service_addresses인데, 내부적으로 kube_service_subnets를 참조함

    ```bash
    sed -i 's/kube_service_subnets/kube_service_addresses/g' /inventory/group_vars/k8s_cluster/k8s-cluster.yml
    ```

- ansible 실행을 위한 컨테이너 실행 후 접속

    ```bash
    docker run --rm -it --mount type=bind,source="$(pwd)"/inventory/sample,dst=/inventory \
      --mount type=bind,source="${HOME}"/.ssh/id_rsa,dst=/root/.ssh/id_rsa \
      quay.io/kubespray/kubespray:v2.27.0 bash
    ```

- 컨테이너 내부에서 클러스터 배포 ansible 실행

    - 20분 정도 소요

    ```bash
    ansible-playbook -i /inventory/inventory.ini --private-key /root/.ssh/id_rsa cluster.yml
    ```

- 테스트

    ```bash
    kubectl get nodes
    ```
