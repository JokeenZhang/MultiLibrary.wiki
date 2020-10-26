## 欢迎

Welcome to the MultiLibrary wiki!

## 文件

config.gradle未上传，现在贴出其内容，关键字段的值应该自己填充，在Jcenter创建对应Repository后，就会获取到对应字段的值，并填充即可。

```groovy
apply from: 'version.gradle'

def config = [:]

config.common_userOrg = 'xxx'//bintray.com用户名
config.common_repoName = 'xxx'//bintray中创建的repo名称
config.common_groupId = 'xxx'//jcenter上的路径
config.common_artifactId = 'xxx'//项目名称
config.common_publishVersion = versions.common_versions_name//版本号
config.common_desc = 'Oh hi, this is a nice description for a project, right?'//描述，不重要
config.common_website = 'https://github.com/JokeenZhang/MultiLibrary'//网站，不重要

ext.config = config
```