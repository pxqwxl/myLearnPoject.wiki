最近在项目中遇到了串资源的问题 主要原因就是全局变量的释放require的缓存 所以我做了如下尝试


# `    collectgarbage("collect")`
#     `print(collectgarbage("count"), "count00")`
#     `require("app.views.mainSceneManager")`
#     `collectgarbage("collect")`
#     `print(collectgarbage("count"), "count1")`
#     `local instance3 = mainSceneManager:getInstance()`
#     `print(instance3.aaa, "aaaaaaaaaaaa====55555")`
#     `instance3.aaa = 3`
#     `print(collectgarbage("count"), "count2")`
#     `instance3 = nil`
#     `print(collectgarbage("count"), "count3")`
#     `collectgarbage("collect")`
#     `print(collectgarbage("count"), "count5")`
#     `package.loaded["app.views.mainSceneManager"] = nil`
#     `collectgarbage("collect")`
#     `print(collectgarbage("count"), "count7")`
#     `mainSceneManager = nil `
#     `collectgarbage("collect")`
#     `print(collectgarbage("count"), "count9")`
***





* [LUA-print] 1927.36328125	count00
* [LUA-print] 1927.923828125	count1
* [LUA-print] getInstance
* [LUA-print] 0	aaaaaaaaaaaa====55555
* [LUA-print] 1928.0966796875	count2
* [LUA-print] 1928.1279296875	count3
* [LUA-print] 1928.048828125	count5
* [LUA-print] 1928.048828125	count7
* [LUA-print] 1927.275390625	count9


当把 package.loaded["app.views.mainSceneManager"]这段代码注释掉 结果如下:

* [LUA-print] 1927.3359375	count00
* [LUA-print] 1927.896484375	count1
* [LUA-print] getInstance
* [LUA-print] 0	aaaaaaaaaaaa====55555
* [LUA-print] 1928.0693359375	count2
* [LUA-print] 1928.1005859375	count3
* [LUA-print] 1928.021484375	count5
* [LUA-print] 1928.021484375	count7
* [LUA-print] 1928.021484375	count9



放开注释把这段代码放到main.lua里 屏蔽掉除搜索路径以外所有代码结果如下：


* [LUA-print] 1505.5166015625	count00
* [LUA-print] 1506.2001953125	count1
* [LUA-print] getInstance
* [LUA-print] 0	aaaaaaaaaaaa====55555
* [LUA-print] 1506.3740234375	count2
* [LUA-print] 1506.4052734375	count3
* [LUA-print] 1506.3251953125	count5
* [LUA-print] 1506.3251953125	count7
* [LUA-print] 1505.5517578125	count9


