# GITLAB-CI安装及使用（for Linux）

#### 1.为系统下载一个二进制文件：

###### Linux x86-64

sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64

###### Linux x86

sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-386

###### Linux arm

sudo curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-arm

#### 2.赋予它执行权限：

```
sudo chmod +x /usr/local/bin/gitlab-runner
```

#### 3.创建GitLab CI用户：

```
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash
```

#### 4.安装并作为服务运行：

```
sudo gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
sudo gitlab-runner start
```

#### 5.注册Runner是将Runner与GitLab实例绑定的过程：

```
sudo gitlab-runner register
Please enter the gitlab-ci coordinator URL (e.g. https://gitlab.com )
https://gitlab.com（token和url在gitlab settings CI/CD 中）
Please enter the gitlab-ci token for this runner
xxx
Please enter the gitlab-ci description for this runner
[hostname] my-runner
Please enter the gitlab-ci tags for this runner (comma separated):
my-tag,another-tag
Please enter the executor: ssh, docker+machine, docker-ssh+machine, kubernetes, docker, parallels, virtualbox, docker-ssh, shell:
shell
```

注册好runner之后会在/etc/gitlab-runner目录下生成一个/config.toml，在里面可以看到自己配置的token和url

看到runner是绿色的证明已经绑定成功并且运行成功了。

在项目Details中CI/CD configuration里面编写脚本。



```
stages:
- build
- package
- deploy
# 构建 Job
build:
  stage: build
  script:
  - echo "=============== 开始编译构建任务 ==============="
  - /usr/local/apache-maven-3.6.1/bin/mvn compile
# 打包
package:
  stage: package
  script:
  - echo "=============== 开始打包任务  ==============="
  - /usr/local/apache-maven-3.6.1/bin/mvn clean package
  - mv /home/gitlab-runner/builds/2d962209/0/backend/farm/target/farm-0.0.1-SNAPSHOT.jar  /home/gitlab-runner/
# 发布
deploy:
  stage: deploy
  script:
  - echo "=================  开始部署项目  ============="
  - echo "start deploy"
  - sh /home/gitlab-runner/jar/shutdown.sh
  - mv /home/gitlab-runner/jar/farm-0.0.1-SNAPSHOT.jar /home/gitlab-runner/jar/backup/farm-0.0.1-SNAPSHOT.jar-$(date +%F-%H:%M:%S)
  - mv /home/gitlab-runner/farm-0.0.1-SNAPSHOT.jar /home/gitlab-runner/jar
  - sh /home/gitlab-runner/jar/start.sh
  - echo "Application is Running!"
```

第一步构建三个stage，然后去构建job，基础三个步骤执行，也可以配置多个job。

这里因为我前面设置的shell所以job里面都用的shell命令
官网文档参考：https://github.com/asdjiushiwo/git-lab-CI/wiki

