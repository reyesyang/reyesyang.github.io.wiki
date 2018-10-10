安装 [virtualenv](https://virtualenv.pypa.io/en/stable/)
```bash
pip install virtualenv
```

创建 Python3 开发环境
```bash
mkdir -p ~/Document/projects/python/
cd ~/projects/python
virtualenv --python=/usr/local/bin/python3 PYTHON3
cd PYTHON3
source bin/activate
```