## JDA WIKI
   JDA项目前端采用了JQUERY（JS框架），BOOTSTRAP（CSS3框架）的组合。
   JDA项目后端采用DJANGO框架。
   JDA项目数据库使用MYSQL。

### 前端结构
   JDA中，前端做成了单页面应用形式，所有交互通过AJAX完成。AJAX使用JQUERY中的方法完成，没有进一步抽象封装。页面中的对话框，封装在DIALOG.JS中，对对话框的操作，只能通过DIALOG.JS暴露的接口进行。
   建议：这个项目中的前端实现应该全部重写。。。充斥着对dom元素的操作，更好的选择是使用ANGULARJS。这种数据驱动的项目ANGULARJS再适合不过了。

### 后端结构
   JDA中，后端使用DJANGO实现，DJANGO最大的好处是自带ADMIN后台。

### 数据库结构
   JDA中，数据库使用MYSQL，如果需要生成数据库，通过DJANGO正向生成即可。