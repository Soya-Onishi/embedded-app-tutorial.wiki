# 概要

GitLabとGitLab RunnerをDockerコンテナで動かす際の内容です。
基本的にコードブロックに記載されているものはGitLab公式のドキュメントから拝借してきたものになります。

# GitLabのセットアップ

GitLabのサーバー立ち上げは以下のコマンドで行えます。

```
sudo docker run --detach \
  --hostname gitlab.example.com \
  --publish 443:443 --publish 80:80 --publish 22:22 \
  --name gitlab \
  --restart always \
  --volume /srv/gitlab/config:/etc/gitlab \
  --volume /srv/gitlab/logs:/var/log/gitlab \
  --volume /srv/gitlab/data:/var/opt/gitlab \
  --shm-size 256m \
  gitlab/gitlab-ee:latest
```

これでブラウザからアクセスできるようになるはずです。
コンテナを立ち上げた直後は裏で初期化処理などを行うので、
しばらく待ってからブラウザで`http://localhost`に移動すると、
GitLabのログイン画面に飛べます。

初期はrootのみアカウントがあります。
rootの初期パスワードは以下のコマンドで調べることができます。

```
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

# GitLab Runnerのセットアップ

## コンテナの立ち上げ

GitLab Runnerの立ち上げもコマンド一発で済みます。

```
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest
```

これでコンテナが立ち上がるはずです。

## Runnerの登録

GitLabとGitLab Runnerが連携するために、GitLab側で設定が必要になります。
管理者権限を持つアカウントが必要なので、rootでログインしてください。

トップページ（Your work > Project）にConfigure GitLabがあるはずなので、そこにジャンプします。
そこから左のサイドバーの中からCI/DI > Runnersを選択します。
次に、右上にNew Instance Runnerがあるのでそこをクリックします。

### Platformの選択

ここからRunnerの登録が開始します。
まずPlatformですが、動作させる環境なので適切なものを選びます。
自分はLinux上で動かしているのでLinuxを選びました。
また、DockerとKubernetesがリストにありますが無視してもらって大丈夫です。

### Tagsの登録

各リポジトリがCIの設定ファイルを書く際に使用するRunnerを選択できます。
使用するRunnerはタグで選択します。
そのタグをここで登録します。一旦ここでは`shared`というタグを作っておきます。

Runner登録後、設定にてタグ無しのCIジョブについて動かすかどうかの設定があるので、
おそらく、ここをONにするとCIの設定で動かすRunnerのタグを指定しなくても動いてくれるようになるはず？

### タイムアウト時間の設定

タイムアウトと判断するまでの時間設定、最低10分とのことなのでとりあえず`600`としておきます。

### トークンの取得

これでCreate Runnerを押すと、GitLabへのURLとアクセストークンを取得できます。
これはGitLab Runner側で使用するのでコピーしておきます。

## Runner側の設定

先ほど取得したURLとトークンを使ってRunner側の設定を行っていきます。
以下のコマンドを入力すればOKです。

```
docker run --rm -v /srv/gitlab-runner/config:/etc/gitlab-runner gitlab/gitlab-runner register \
  --non-interactive \
  --url <ここにURL> \
  --token <ここにトークン> \
  --executor "docker" \
  --docker-image alpine:latest \
  --description "docker-runner"
```

ちなみに自分はGitLabのコンテナを立ち上げるときに`--hostname gitlab.example.com`としていたので、
URLも`http://gitlab.example.com`となっていたのですが、
DNSには当然このドメインとGitLabコンテナのIP紐付け情報は入っていないため、Runner側は設定を失敗してしまいます。

そのため、`docker inspect gitlab`でネットワーク関連の情報を取得します。
ここでIPアドレスが`"IPAddress": "172.17.0.2",`となっていたので、
`http://172.17.0.2`とすることでアクセスできました。
当然、IP直打ちはあまりいいことではないと思いますので、何らかの別の方法を考える必要がありそうです。

Executorについては何者なのかがよく分かっていないのですが、今回はとりあえず`docker`としています。
また、Dockerイメージについても今回は`alpine:latest`を指定しています。

ここまででRunner側の設定は終わりです。
最後に設定を反映させるために`docker restart gitlab-runner`でコンテナ再起動を行います。

また、上でドメインの解決ができないために起こる問題がありましたが、
同様の理由でRunnerが実際にリポジトリをクローンして動かすときにもリポジトリのアドレスの名前解決ができずジョブがこけてしまいます。
これについては`/src/gitlab-runner/config/config.toml`の中に設定を追加します。
今回の場合は、`[runners.docker]`の中に以下を追加します。

```
extra_hosts = ["gitlab.example.com:172.17.0.2"]
```

こちらも設定変更を反映させるためにコンテナの再起動が必要です。

# Runnerを動かす

デモ用のリポジトリを作成します。
自分はrootとは別に一般ユーザのアカウントを作成したので、
それを使ってリポジトリを作成します。
ちなみにここでもクローン時にドメインの名前解決ができない問題がつきまといます。
とりあえず`/etc/hosts`に`172.17.0.2     gitlab.example.com`としておけば大丈夫です。

クローンしたリポジトリに`.gitlab-ci.yml`を追加します。

```
build-job:
  tags:
    - shared
  stage: build
  script:
    - echo "Hello, $GITLAB_USER_LOGIN!"

test-job1:
  tags:
    - shared
  stage: test
  script:
    - echo "This job tests something"

test-job2:
  tags:
    - shared
  stage: test
  script:
    - echo "This job tests something, but takes more time than test-job1."
    - echo "After the echo commands complete, it runs the sleep command for 20 seconds"
    - echo "which simulates a test that runs 20 seconds longer than test-job1"
    - sleep 20

deploy-prod:
  tags:
    - shared
  stage: deploy
  script:
    - echo "This job deploys something from the $CI_COMMIT_BRANCH branch."
  environment: production
```

ほぼ公式から引っ張ってきたものそのままですが、
公式では`tags`の部分がなく、今回登録したRunnerでは動いてくれません。
Runnerには`shared`タグを設定しているので、それを`tags`に指定しています。

これでRunnerが動くようになるのでリモートにプッシュします。
GitLab上のリポジトリでRunnerが動いていることを確認するには
左のサイドバーからBuild > Pipelineで確認することができます。

