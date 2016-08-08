挂件提供以下几种：
```
# Widgets
widgets:
    - tagcloud
    - series
    - recent_posts
    # - category
    # - archive
    # - tag
    - links
```
这里重点说一下`series`,如果想将一个分类添加成系列的话，可以这样配置：
```yml
series:
    Sublime:
        image_url: http://7xveyh.com1.z0.glb.clouddn.com/sublime-text-mastery.jpg
        title: 优雅的Sublime
```
比如说博客下有很多Sublime系列的文章，为了很明显的显示出来可以添加series参数。毕竟分类有时候效果并不突出。

image_url为图片地址
title为系列标题

展示效果如下：

![Series](http://7xveyh.com1.z0.glb.clouddn.com/series2.png)