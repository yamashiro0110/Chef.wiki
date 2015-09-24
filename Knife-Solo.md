*****
## knife solo

Chef Soloの実行をリモートで行うUtility。

* リポジトリ作成

```
knife solo init ${REPO_NAME}
```

* ノードをプロビジョニングする

```
sudo knife solo bootstrap ${NODE_NAME}
```

> このコマンドを実行するとnode以下にjsonが作成される

> knifeをsudoで実行する必要がある場合は、
> `/var/root/.ssh/config`に、`vagrant ssh-config --host ${HOST_NAME}`の設定をする必要がある


* クックブックを作成

```
knife cookbook create ${COOK_BOOK_NAME} -o site-cookbooks
```

* Nodeをプロビジョニングする

```
sudo knife solo cook ${HOST_NAME}
```

> sudo knife solo cook sample.chef

* コミュニティクックブックを探す

```
knife cookbook site search ${QUERY}
```
