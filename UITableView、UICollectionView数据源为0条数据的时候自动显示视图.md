## 数据源为0条数据的时候自动显示视图

* CLEmptyView.swift 空数据视图，完全可以自定义UIView代替
* UIScrollView+CLEmtpyView.swift 扩展逻辑文件extension

### Pod第三方库实现面向切面编程swizzlingMethod：pod 'Aspects'
```swift
//黑科技 面向切面编程 AOP
let wrappedBlock:@convention(block) (AspectInfo)-> Void = { aspectInfo in
	// 你的代码
	print("黑科技 面向切面编程 AOP")
	self.makeEmptyView()
}
let wrappedObject: AnyObject = unsafeBitCast(wrappedBlock, to: AnyObject.self)
do {
	try self.aspect_hook(#selector(UITableView.reloadData), with: AspectOptions.positionBefore, usingBlock: wrappedObject)
}catch{
	print(error)
}
