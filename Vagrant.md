*****
## Vagrant

仮想マシン(VM) VirtualBoxのCUIフロントエンド

> pw: vagrant

* VagrantでCentOS-6.7を構築する

```
vagrant box add ${VM_NAME} http://opscode-vm-bento.s3.amazonaws.com/vagrant/virtualbox/opscode_centos-6.7_chef-provisionerless.box
```
> opscode-centos-6.7

* Vagrantを初期化

```
vagrant init ${VM_NAME}
```

* 起動

```
vagrant up
```

* 停止

```
vagrant halt
```

* 破棄

```
vagrant destroy
```

* ゲストOSにホスト名でssh接続できるように設定する

```
vagrant ssh-config --host ${HOST_NAME} >> ~/.ssh/config
```

* プロビジョニングを有効にして起動する

```
vagrant up --provision
```

*****
## Vagrant Plugin

* インストール

```
vagrant plugin install ${PLUGIN_NAME}
```

* vagrant-omnibus

仮想サーバ起動時にChefがインストール済みでない場合に、インストールする。

* Sahara

仮想サーバに対する変更を管理する。rollbackで最後にcommitした時点まで戻すことができる。
