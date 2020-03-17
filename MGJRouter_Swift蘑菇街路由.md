### 1.CocoaPods导入MGJRouter库
```
pod 'MGJRouter_Swift'			# 蘑菇街路由Swift版本
```
### 2.加载注册URL
>这里使用扩展类实现：MGJRouter+CLExtension.swift
```swift
/// 首页模块
struct MGJHome {
	static let `default`        = "default"
	static let home             = "mgj://home/home"			// 首页
}

/// 朋友圈模块
struct MGJMoments {
	static let `default`        = "default"
	static let home             = "mgj://moments/home"		// 首页
	static let details          = "mgj://moments/details"	// 详情
	static let publish          = "mgj://moments/publish"	// 发布
	static let edit             = "mgj://moments/edit"		// 编辑
}

/// 用户模块
struct MGJUser {
	static let `default`        = "default"
	static let home             = "mgj://user/home"			// 首页
	static let info             = "mgj://user/info"			// 个人信息
	static let profile          = "mgj://user/profile"		// 个人简介
	static let edit           	= "mgj://user/edit"			// 编辑
}

extension MGJRouter {
	class func loadRegister() {
		/// 用户信息
		MGJRouter.registerWithHandler(MGJUser.info) { (routerParameters) in
			let viewController = CLUserInfoViewController.init() 
			viewController.routerParameters = routerParameters!
			getCurrentViewController()?.navigationController?.pushViewController(viewController, animated: true)
		}
		/// 用户信息编辑
		MGJRouter.registerWithHandler(MGJUser.edit) { (routerParameters) in
			let viewController = CLUserInfoEditViewController.init()
			viewController.routerParameters = routerParameters!
			getCurrentViewController()?.navigationController?.pushViewController(viewController, animated: true)
		}
		
	}
}
```

### 3.加载注册调用
```swift
/// 路由注册
MGJRouter.loadRegister()
```

### 4.进行路由跳转，并进行传参和回调闭包
```swift
/// 传到下一个页面的参数
let parameters : Dictionary = ["content": "CarrySniper",
			       "placeholder" : "输入昵称",
			       "doneHandler" : { (content : String) in
	print(content)
}
] as [String : Any]
/// 进行路由跳转
MGJRouter.open(MGJUser.edit, parameters, nil)
```

### 5.下一个页面接收参数
```swift
let parameters : Dictionary = self.routerParameters[MGJRouterParameterUserInfo] as! [String: Any];
```

End