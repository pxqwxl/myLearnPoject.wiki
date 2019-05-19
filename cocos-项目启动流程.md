cocos项目入口从c++ main函数启动 在main函数中获取similar然后 调用similar - run() 
similar-run（）中对项目路径等配置进行初始化然后 初始化 AppDelegate 对屏幕大小等数据进行初始化，创建 glview，然后初始化director设置glview和帧率 最后获取单例 application 调用 run()函数

切换场景时  director类首先将将要切换的场景压住队列中 当下一次mainloop执行时 将场景替换  