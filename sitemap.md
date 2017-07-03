## 1. 密码
sitemap的url中含有随机6字符密码（为了防止别人抓取sitemap进行采集） 
这串密码在网站目录的config.php最后一行可以看见  
> 只有完成网站初始化才会生成这个文件

sitemap生成地址为/?密码

*** 
## 2.提交
生成的sitemap保存在网站目录下的sitemap里，一个栏目一个sitemapindex，命名为sitemapindex-密码-栏目url.xml  
提交的时候只需要提交sitemapindex即可，搜索引擎可以自动识别里面的内容  

***