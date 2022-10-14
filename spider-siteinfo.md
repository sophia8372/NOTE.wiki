```
# 登入
su tung

# 切換執行目錄
cd /mnt/c/code/spider-siteinfo/

# 開啟不需要token或者密碼的jupyterlab
python -m jupyterlab --ip=* --NotebookApp.password='' --NotebookApp.token='' &
Note: NumExpr detected 12 cores but "NUMEXPR_MAX_THREADS" not set, so enforcing safe limit of 8.

# 查看CPU
htop

# 執行 src/siteinfo/cli.py
python -m src.siteinfo.cli

ModuleNotFoundError: No module named 'Wappalyzer'
# 安裝Wappalyzer
python -m pip list |grep Wappalyzer

[##](https://keep.google.com/u/1/#label/%23) 於開發目錄做開發模式安裝 (可編輯)
python -m pip install -e .

# 安裝itables
python -m pip install itables
```

chart-test.ipynb
gsc = pd.read_csv(r'data/googleConsole/keywords-202206-202208.csv').rename(columns = {'keywords':'keyword'})
display(gsc.head(100))
exit()
執行下面要跑150萬筆

JupyterLab
執行Terminal
python -m pip install geopandas
python -m pip install lets_plot
