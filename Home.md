## ECS(FARGATE)のデバッグ手順

今回実施しているハンズオンでは、FARGATEの1.4以上を利用しています。
また、IAMロールでECS Execを利用できるように設定おり、コンテナに接続する必要がある場合はこちらを利用します。

### ECS Execとは

`docker exec` のようにコンテナに接続ができる便利なサービスです。

内部的にはSSMを利用しているようなので、IAMロールなどはタスクロールに設定しておく必要があります。（このリポジトリのタスクには設定済み）

https://dev.classmethod.jp/articles/ecs-exec/

### ローカル環境側の準備

事前に接続する側のローカルマシンでも `session-manager-plugin` のインストールが必要です

### ECS Execコマンドの実行

AWSマネジメントコンソールから

クラスター → タスク　と移動して起動しているタスクを選択します。

その後タスクの IDをコピーして以下のように実行します。

```bash
aws ecs execute-command --cluster color-app-cluster --task ${コピーしたタスクID} --container color --interactive --command "/bin/sh"
```

準備ができている場合は、以下のようにコマンドが実行できるはずです。

```
The Session Manager plugin was installed successfully. Use the AWS CLI to start a session.


Starting session with SessionId: ecs-execute-command-0cac7e33b30076786
/opt # echo "やったぜ"
やったぜ
/opt # 
```

### トラブルシューティング

なぜか接続できない場合、https://github.com/aws-containers/amazon-ecs-exec-checker こちらのリポジトリのコマンドを実行してみてください。

これで接続できない場合は何が足りないか教えてくれます。

以下のような形で

```bash
 ./check-ecs-exec.sh color-app-cluster be9908d430494cf18de93f0fb905dc1e
> SSM PrivateLink "com.amazonaws.ap-northeast-1.ssmmessages" not found. You must ensure your task has proper outbound internet connectivity.
```