### Target: ./*.py Rather than python *.py
```shell
./rfc_downloader.py   <-  python rfc_downloader.py
```

#### 1. Update shebang in line one to declare interpreter, my shebang is:
```python
#!/usr/local/bin/python3
```

change to your pytho3's path,such as:
```python
#!/usr/local/python
```

#### 2. Add Executable permissions
```shell
sudo chmod +x rfc_downloader.py
```
