在命令行上创建新的存储库

    echo "# xxx" >> README.md
    git init
    git add README.md
    git commit -m "first commit"
    git branch -M main
    git remote add origin https://github.com/WPF-ALG/xxx.git
    git push -u origin main

从命令行推送现有存储库

    git remote add origin https://github.com/WPF-ALG/xxx.git
    git branch -M main
    git push -u origin main

在本地调试和修改之后的代码，需要上传到Github上面，常用的操作指令记录下来。

    git init
    git add .
    git status
    git commit -m "This is a new commit"
    git remote add origin xxx@xxx/test.git
    git push origin master

如果push的过程中提示github上某些文件是本地没有的，需要先pull。

    git pull origin master



