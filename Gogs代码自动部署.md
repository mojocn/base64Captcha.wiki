## 知识储备
* [设置ssh免密码登陆linux](https://www.jianshu.com/p/e9db116fef8c)
* [linux执行多行命令](https://stackoverflow.com/questions/4412238/what-is-the-cleanest-way-to-ssh-and-run-multiple-commands-in-bash)

***
1. 你代码需要部署到的服务器叫d_server(www.host.com); 你gogs安装的服务器叫做g_server(git.host.com)
2. g_server有两个用户一个root,另外一个是gogs运行的用户也是gogs官方推荐的用户git
3. 把你的d_server的公钥添加的你要自动部署的仓库中,配置正确的效果:登陆到d_server,使用git clone 可以面密码克隆要部署的代码
4. 把你的g_server的公钥添加到d_server allow_keys里面去,正确效果是 在g_server上可以免密码登陆到d_server
5. 在gogs的仓库中设置git的post_recieve hook-脚本
```shell
ssh -T root@www.host.com <<'ENDSSH'
      source ~/.bashrc
      source /etc/profile
      source ~/.bash_profile
      project_dir="/game/ixiaofang/webSPA"
      cd $project_dir
      git reset --hard
      git pull
      cnpm install
      npm run build
      build_dist='/game/ixiaofang/webSPA_dist/'
      rm -rf $build_dist
      cp -R dist $build_dist
ENDSSH
```