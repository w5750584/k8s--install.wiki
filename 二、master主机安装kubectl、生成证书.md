### 1、下载最新版本server二进制文件,文档以1.9.1为例:  
    wget https://dl.k8s.io/v1.9.2/kubernetes-server-linux-amd64.tar.gz
    tar zxvf kubernetes-server-linux-amd64.tar.gz
    cp kubernetes/server/bin/kubectl /usr/local/bin

  所有版本更新日志：https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG.md

  备注：kubectl是先决条件，所以先安装它。