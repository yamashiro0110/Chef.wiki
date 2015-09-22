*****
## Chef Solo (ゲストOS)

ノード上でChefを実行するもの

* Chefをインストール

```
curl -L https://www.chef.io/chef/install.sh | sudo bash
```

* CookBookを作成する

```
sudo knife cookbook create hello -o /var/chef/cookbooks
```

* 実行する

```
sudo chef-solo -o hello
```

* dstatをインストールするクックブック

```
sudo knife cookbook create dstat -o /var/chef/cookbooks
```
> 自分で`recipes/default.rb`を編集する
