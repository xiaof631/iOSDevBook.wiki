> 需求场景:用户首次安装应用后，采集设备信息回传给后台，后台生成一个用户ID，并返回一个包含用户ID的对象。由前端持久化数据，要求用户卸载应用，下次进入无需再次注册，保证同一个设备用户的唯一性。

持久化实现如下：

```swift
  var userInfo:UserInfoModel?{
        didSet{
            let user:String? = userInfo?.kj.JSONString()
            let userDict = userInfo?.kj.JSONObject()
            UserDefaults.standard.setValue(userDict, forKey: "user")
            keyChain["user"] = user
            userDefaultGroup?.setValue(userDict, forKey: "user")
            debugPrint("===============UserInfo:\(user ?? "")")
        }
    }
```

用户数据获取如下:

```swift
func loadUserInfo() -> UserInfoModel?{
    var userInfo:UserInfoModel?
    var user:[String:Any]? = UserDefaults.standard.dictionary(forKey: "user")
    if user == nil{
        user = userDefaultGroup?.dictionary(forKey: "user")
    }
    if let _user = user{
        userInfo = _user.kj.model(MW_UserInfoModel.self)
    }else if let userInfoStr = keyChain["user"]{
        userInfo = userInfoStr.kj.model(MW_UserInfoModel.self)
    }
    return userInfo
}

```

上线后，经常有购买了终身会员的用户反馈，重启手机或者重新进入应用后，会员身份丢了。因为用户终身会员身份与用户ID是绑定的，就采用了一系列日志的方式来进行排查问题。最后定位到用户在重新进入应用后，没有获取用户持久化的数据，导致重新注册了一个全新的userID，导致会员身份也跟随着一起失效。

> 理论上用户购买了终身会员，通过恢复购买的方式是可以重新生个一个凭证，并与新的用户id进行绑定的。并恢复会员身份的，但为什么这个也失效了？这是另外踩的一个坑，再另外一个文章中讲解

**现象找到了，那就一一排查原因吧？**

*首先想到的我们提供了帐号注销功能，用户是不是点击了注销帐号(会清除保存的持久化数据)，后面又重新进入，导致了重复注册。通过增加日志上传的方式，后面证明有重复注册行为的用户，并没有注销帐号的动作。那么就排除了这一点。*



**会不会是UserDefaults本身存储和读取的问题？在某些特定情况下读、存失效**

**会不是会keyChain本身存储和读取的问题？ 在某些特定情况下读、存失效**



为了验证这一问题，然后在每个请求的url后面将**UserDefaults、keyChain、userDefaultGroup**三种方式读取的userId进行拼接，通过查看nginx日志发现，用户请求的时候的确发现数据有为空的情况出现。



**尽管知道了会有数据读取丢失的情况，但到底是什么原因造成，也查询了一些资料，并没有太多明确的答案。为了能完全保证用户二次进入应用的时候能够获取到userId,保证不会重复注册，又采了以下方案来保存首次用户注册的信息中的UserId、用文件的方式保存到沙盒和keyChain中，并在每个请求的Url后面，再加上这三种方式获取的userId**

```swift
private func saveUserId(_ userId:String?){
     if let _userId = userId,_userId.count > 0{
          self.userId = userId
            /// 沙盒地址
          let url = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0].path  + "/userId.txt"
          try? _userId.write(to: URL(fileURLWithPath: url), atomically: true, encoding: .utf8)
            // Group共享文件夹地址
          let gUrl = FileManager.jsonDataFullFolder + "userId.txt"
          try? _userId.write(to: URL(fileURLWithPath: gUrl), atomically: true, encoding: .utf8)
          keyChain["userId"] = _userId
           debugPrint("===============UserId:\(userId ?? "")")
      }
 }
```



**非常遗憾的，采取后一种方式持久化的userId，通过查看日志，仍有丢失的情况出现，到这个时候，其实已经有些怀疑人生了。**

**这5种存储方式都是iOS最常规的数据持久化方式，如果这都不保证数据正常的存、取。那还能有什么更靠谱的方式？**



没办法再一次梳理代码流程，从AppDelegate 整个生命周期的流程开始排查。***&#x20;以下内容是问题没有解决前的三个主要生命周期里的调用事件***

```swift
 func application(_ application: UIApplication, willFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
       // 最早的注册函数在此调用
        return true
 }
 
 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
     // 实例化Window 设置RootVC
     // 进行相关SDK初始化等
 }
 
 func applicationDidBecomeActive(_ application: UIApplication) {
     // IDFA权限的获取请求
 }
```

最早排查的的时候，其实并没有排查出什么问题来。压根就没有想到**UserDefaults、keyChain、userDefaultGroup&#x20;**&#x5B58;、取数据和应用的生命周期有什么关系。但这个**userId**读取异常影响非常大，是一定要想办法解决的。然后每天在大量业务代码开发的基础上，还要抽出时间来思考到底是什么原因造成数据读取异常的。

有一天晚上突然想到，一次审核的时候，因为在元数据中提到有要获取IDFA，但审核在审核的时候，申请权限的弹窗并没有正常弹出。然后查资料才知道，**ATTrackingManager.requestTrackingAuthorization** 这个方法的调用需要要applicationDidBecomeActive这个生命周期里进行，否则弹窗很可能并不能出现。

***再联想到userId偶发的无故丢失的异常会不会也是因为在不适合的生命周期里调用了注册，然后数据偶发没有读到不到，又进行了一次全新的用户注册？***

既然有了怀疑的地方，那就先改改看，如果不能解决问题，再来查找原因。

如果有了以下的改动：将用户注册方法移到 **applicationDidBecomeActive&#x20;**

```swift
func application(_ application: UIApplication, willFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
       // 调用 UserDefaults、keyChain、userDefaultGroup 读取用户信息的方法，并将结果以日志的行式进行上报
        return true
 }
 
 func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
     // 实例化Window 设置RootVC
     // 进行相关SDK初始化等
 }
 
 func applicationDidBecomeActive(_ application: UIApplication) {
     // IDFA权限的获取请求
     // 用户用户流程移到此生命周期
 }
```

> **然后，就没有然后，问题神奇的解决了\~，但这个问题前前后后持续了快3个月的时候，也没有少被运营的伙伴呛。其实在最早的时候就已经怀疑是因为调用的时候不对造成的，但一直不相信这个原因，然后在其它的方面各种找，找啊找，就找了快三个月。**
>
> 所以这一次bug修复给我最大的启示就是，解决问题的思路真的不能受限，不能抱着以前旧的经验来处理问题。问题产生的根源，有的时候往往就是藏在你怀疑但不相信的地方。


