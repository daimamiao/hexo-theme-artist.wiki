主题配置主要包括这几个部分：`menu`和'customize'
## menu
```yml
# Menus
通过这个可以定义导航条，其中左边是显示的名字，右边是地址
menu:
  归档: archives
  分类: categories
  标签: tags
  关于: about
```
需要注意的是如果想使用`categories`和`tagS`,还需要把主题文件夹下的`_source/categories`和`_source/tags`复制到站点文件夹下的`source`里面