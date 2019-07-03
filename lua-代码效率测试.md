在写代码过程中经常会遇到for循环  下面是对for循环的一些效率测试
先执行10亿次空循环 
    local time1 = os.clock()
    local a = 0
    print(time1,"time1")
    
    for i = 0, 1000000000 do

    end
    print(os.clock()- time1,"time2")
用时大概只有0.3秒
当你在循环中执行 简单的变量赋值操作时或者判断时


   for i = 0, 1000000000 do


       a = 0


   end


所用时间还是0.3秒这就说明赋值和判断几乎是不损耗什么时间的
但是 当你对a做累加时

   for i = 0, 1000000000 do


       a = a+1


   end


当你在再加100次循环 


    for i = 0, 1000000000 do


        for j = 1, 100 do 


        end
    end

这时用时是  41.881当你

    for i = 0, 1000000000 do


        for i = 1, 60 do 


        end
        for j = 1, 40 do 


        end

    end


这样加入一百次循环时
用时 54秒 这时候就看出效率明显的有所下降
但是 更夸张的来了 当你把最外层for循环扩大100倍时 

   for i = 0, 100000000000 do
 
   end

用时竟然用了118.234秒！！！

