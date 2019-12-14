第一步：注册账号（已经有了）

第二步：创建私人仓库

第三：本地选择一个文件夹，git init 

第四：这是最关键的一步，生成ssh（本质上就是等同于身份认证的作用） 
 ssh-keygen -t rsa -C "*****@**.com“

第五：找到生成的ssh文件；（默认C:\Users\Administrator\.ssh\id_rsa.pub)，然后复制文本内容，
![](https://img-blog.csdnimg.cn/20190109153323737.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L25pbmd5YW5nZ2VnZQ==,size_16,color_FFFFFF,t_70)
然后进入git个人中心，点击Settings-SSH and GPG keys，再点击新建ssh,粘贴过去就完事了；

第六步：测试是否连接上；命令如下：
 ssh -T git@github.com

第七步：设置邮箱名与用户名

    git config --global user.name"ddd"

    git config --global user.email"ddd"

第八步:：选择要连接的仓库；命令如下：
 git remote add origin git@github.com:用户名/仓库名.git  
                         
上面已经大功告成。

from: https://blog.csdn.net/ningyanggege/article/details/86155479