### Install pip
```bash
sudo apt install python-pip
```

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
> export PROJECT_HOME=$HOME/Documents/Project/private/python  # find / -name virtualenvwrapper.sh
> source /usr/local/bin/virtualenvwrapper.sh

### 创建项目，安装 Django
```bash
mkproject --python=python3 mysite
pip install Django
```

### ISSUE
#### No module named distutils.spawn virtualenv python3
```bash
sudo apt-get install python3-distutils
```
