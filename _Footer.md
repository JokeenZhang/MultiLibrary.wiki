仓库中缺少的文件：config.gradle：

```groovy
apply from: 'version.gradle'
//api versions就是一个map，它里面将我们的依赖名称和版本号以[key,value]的形式保存的
def config = [:]

config.common_userOrg = 'jok'//bintray.com用户名
config.common_repoName = 'library'//bintray中创建的repo名称
config.common_groupId = 'com.zzq.common'//jcenter上的路径
config.common_artifactId = 'and_ios'//项目名称
config.common_publishVersion = versions.common_versions_name//版本号
config.common_desc = 'Oh hi, this is a nice description for a project, right?'//描述，不重要
config.common_website = 'https://github.com/JokeenZhang/MultiLibrary'//网站，不重要

ext.config = config
```