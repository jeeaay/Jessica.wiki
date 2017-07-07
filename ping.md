## 1. 访问  
/?ping=密码 打开ping页面  

注意：该功能需要php7.0-curl扩展，如果是按照之前的流程配置的服务器，没有安装这个扩展

```bash
# 安装php7.0-curl扩展
apt install php7.0-curl
```

> 密码在网站目录下的`config.php`里可用找到  

***

## 2. 注意

如果提交频率过高会导致k站 所以请适量提高时间间隔  

目前yandex不能提交(提示格式错误)，该问题正在研究中  

其余搜索引擎并没有找到ping的入口，估计是没有提供，如果你有发现好的入口请发[Issues](https://github.com/jeeaay/Jessica/issues)给我，我会尽快加上   

> ping的自动提交入口一般是RPC2，不是sitemap提交入口

另外google在国内服务器提交不了

***
## 3. sitemapindex提交

会自动提交当前域名下的sitemapindex，请确定该文件已经生成  

>sitemap生成参考：[sitemap](https://github.com/jeeaay/Jessica/wiki/sitemap)

提交的主要内容包含网站标题&网站首页，将使用当前域名初始化时配置的网站标题&当前域名的/作为首页  

***

## 4. 内容提交
 
随机提交一个栏目里的文章