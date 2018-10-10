### 安装 [virtualenv](https://virtualenv.pypa.io/en/stable/)

virtualenv 介绍：https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/001432712108300322c61f256c74803b43bfd65c6f8d0d0000
```bash
pip install virtualenv
```

### 安装 [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/index.html)
```bash
pip install virtualenvwrapper
```

编辑 ~/.zshrc 文件，添加下面内容
> export WORKON_HOME=$HOME/.virtualenvs  
> export PROJECT_HOME=$HOME/Documents/Project/private/python  
> source /usr/local/bin/virtualenvwrapper.sh

### 创建 Python3 开发环境
```bash
mkvirtualenv --python=python3 PYTHON3
workon PYTHON3
```