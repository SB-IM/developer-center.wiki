开发者指南
=====
## 不要在master分支上开发！！！

尤其是已经上线的项目

开发请在 dev 分支上进行

如下图所示：

    master
    |
    | \ 
    |   dev 
    |    |
    |    |   \
    |    |   feature
    |    |   /
    |    merge
    |    |
    |   /
    |  /
    merge

master 分支会连接 ci 系统 自动化构建发布

## 强制！配置文件请与代码分离

例：config.json 为配置文件

一个比较简单的办法
```bash
cp config.json config-dist.json
echo ./config >> .gitignore
```