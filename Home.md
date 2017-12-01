Welcome to the SE_Project wiki!

# 获得数据的方法
### 模拟登陆
向学校的登陆页面发送post请求（含账号、密码），将返回的cookie保存，以后的访问就用这个cookie加进请求就行了。
但现在的问题是要访问课程网站，它进入801页面(sep.ucas.ac.cn/portal/site/16/801)后，会执行一个重定向的过程，代码是这个：

>`ESPN_refresh=window.setTimeout(function(){window.location.href='http://course.ucas.ac.cn/portal/plogin?Identity=4a7e7312-3638-434d-9060-f440eba61507&roleId=801'},0);`

然后网页的cookie就变了。值得一提的是，801页面还有这么一段
>`$.ajax({`<br />
`  url:"http://course.ucas.ac.cn/portal/logout", <br />async: true,`<br/>
`  success:function(data) {}`<br/>
`});`

实在是不懂它的意思，还要logout再去访问course页面？现在就是不能很好的处理这个重定向的问题。

-------------------12月1日更新-------------------

logout不用管，原先不能正确重定向的问题在于虽然我们的request header对了，但还有query string需要加在请求里。
在代码中是这么一段

>`params = extract_param(url)`  
`uri = URI.parse(url)`  
`uri.query = URI.encode_www_form(params)`

这样就可以进入课程网站了！

#bug报告
不知道干了什么，rails s出问题：

>`Missing helper file helpers/c:/users/atu/documents/git_hub/se_project/app/helpers/application_helper.rb_helper.rb
AbstractController::Helpers::MissingHelperError`  <br/>
`(Missing helper file helpers/c:/users/atu/documents/git_hub/se_project/app/helpers/application_helper.rb_helper.
rb):`
`app/controllers/application_controller.rb:1:in <top (required)>`<br />
`app/controllers/users_controller.rb:1:in <top (required)>`

#bug已解决，是因为我的电脑里装了两个ruby，用github开启command页面默认的ruby版本太低，用Command Prompt with Ruby and Rails开命令窗就行。