coupon.py
=========


----------


京东优惠券相关模块
-----------------------
Coupon是一个类，直接继承Account类，每实例化一个Coupon相当于新建了一个京东账户。

    class Coupon:
        def __init__(self, username, pwd, rk_um, rk_pw)
        # 初始化京东用户名，密码，若快用户名，密码
        
        def get_ajd_coupon(self,url,starttime):
        #领取a.jd.com的优惠券（支持京豆卷），url可以通过get_ajd_list()获得
        
    multi_couponA(username, pwd, rk_um, rk_pw, thread_amount,delay
    starttime, endtime,couponURL)
    #领卷模式A的单/多线程领卷函数,delay为每个进程两次领卷的延迟时间,建议设置为0.1
    
    get_ajd_list('http://a.jd.com/')
    #获取a.jd.com任意页面的所有优惠券领取地址（支持京豆卷）


领卷模式A逻辑：
--------
无脑重复领卷进度，不断进行打码，领卷，适合半黑号及不放卷时使用