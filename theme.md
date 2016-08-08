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

## Customize
Customize主要控制主题的外观细节问题
### Logo
`enabled`为`true`时即显示网站logo，否则关闭。`width`和`height`分别控制logo图片的高度。而`url`则是logo图片的位置，可以自己定义
```yml
logo:
    enabled: true
    width: 40
    height: 40
    url: images/logo-header.png
```
**注意：**logo的高度和宽度不要加`px`

### Profile
Profile是显示个人信息的地方
```yml
profile:
    enabled: true
    avatar: css/images/avatar1.png
    gravatar: 
    author: XCC
    author_title: Web Developer & Designer
    location: GuangDong, China
    follow: https://github.com/iamxcc/
```
**enabled:** 是否开启该功能

**avatar:** 头像图片路径

**gavatar:** enter your Gravatar email address to enable Gavatar, this will override your avatar configuration

**author:** 博主名字

**author_title:** 简介

**location:** 博主位置

### Highlight
Artist支持60多种代码高亮主题。你可以去`theme/artist/source/css/_highlight`文件夹下去选择一种。

`highlight: tomorrow`

### Thumbnail
`thumbnail: true`
控制文章是否显示缩略图

那么怎么添加缩略图呢？

你可以在你文章的`front-matter`处添加如下图像路径即可

```markkdown
title: Hello World
date: 2016/8/7 20:46:25
+ thumbnail: https://example.com/image.jpg
---
```
###Favicon
添加网站图标,比如：

`favicon: favicon.png`

### Social Links
添加个人网站信息，左侧`github`和`V2EX`为显示的名字，对应的是网站地址。

```yml
social_links:
    github: https://github.com/iamxcc/hexo-theme-artist
    V2EX: https://www.v2ex.com/member/ybzbxcc
```
### Social Icon
与social links结合，定义个人网站的图标，由于artist使用的图标库是awesomefont，所以可以去官网挑选。

比如是`github`，则对应的是`fa-github`
```
social_icons:
        github: github
        V2EX: codepen
```