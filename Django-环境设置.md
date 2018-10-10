### 安装 [virtualenv](https://virtualenv.pypa.io/en/stable/)

virtualenv 介绍：https://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/001432712108300322c61f256c74803b43bfd65c6f8d0d0000
```bash
pip install virtualenv
```

### 创建 Python3 开发环境
```bash
mkdir -p ~/Document/projects/python/
cd ~/projects/python
virtualenv --python=/usr/local/bin/python3 PYTHON3
cd PYTHON3
source bin/activate
```