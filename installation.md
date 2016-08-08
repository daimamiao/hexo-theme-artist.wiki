1. 在终端窗口下，定位到 Hexo 站点目录下。使用 Git checkout 代码：
```bash
$ cd your-hexo-site
$ git clone https://github.com/iamxcc/hexo-theme-artist themes/artist
```

2. 打开hexo下的_config.yml文件，修改theme为artist,即：
```
theme: artist
```

3. 主题使用Insight Search作为默认引擎，所以需要安装hexo-generator-json-content
```bash
$ npm install -S hexo-generator-json-content
```