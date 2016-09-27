Welcome to the mynotes wiki!
# notes for git
<prv>
ssh-keygen -t rsa -C "wanghui@gsafety.com"
测试：ssh -T git@github.com
git config –global user.name "wanghui"
git config –global user.email "wanghui@gsafety.com"

克隆到本地：
git clone https://github.com/wanghuijava/wanghui-test1.git
如果已存在：
git fetch origin
git merge origin/master
或git pull origin

更改
git add .
git commit -m"your comments"
git push -u origin master

git status

远程本地都有，对应起来
git remote add origin https://github.com/wanghuijava/wanghui-test1.git



…or create a new repository on the command line


Copy to clipboard 
echo "# wanghui-test2" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin git@github.com:wanghuijava/wanghui-test2.git
git push -u origin master



…or push an existing repository from the command line


Copy to clipboard 
git remote add origin git@github.com:wanghuijava/wanghui-test2.git
git push -u origin master


…or import code from another repository

You can initialize this repository with code from a Subversion, Mercurial, or TFS project.


下面把它换成ssh方式的。

1. git remote rm origin
2. git remote add origin git@github.com:yuquan0821/demo.git
3. git push origin 
</prv>
