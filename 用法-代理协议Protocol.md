## 代理协议Protocol，实现optional可选方法

* 定义Protocol，声明属性和方法
* 扩展extension protocol，实现optional可选方法

```swift
/// Protocol代理
public protocol CLEmptyDataSource {
	
	/// 空数据时UI设置回调
	///
	/// - Parameter scrollView:
	/// - Returns: 回调设置的emptyView
	func cl_emptyViewDataSource(_ scrollView: UIScrollView) -> UIView?
	
	/// 空数@objc @objc 据UI偏移设置回调
	///
	/// - Parameter scrollView:
	/// - Returns: 偏移量
	func cl_emptyViewOffset(_ scrollView: UIScrollView) -> CGPoint?
}

/// 让CLEmptyDataSource的代理方法变可以选实现
extension CLEmptyDataSource {
	func cl_emptyViewDataSource(_ scrollView: UIScrollView) -> UIView? {
		return nil
	}
	
	func cl_emptyViewOffset(_ scrollView: UIScrollView) -> CGPoint? {
		return nil
	}
}
```

* 修饰Protocol，让protocol不为nil，且可以响应的时候做操作
```swift
var offset = CGPoint(x: 0.0, y: 0.0)
/// 判断 1、是不是实现了代理；2、是不是实现了cl_emptyViewOffset()方法
if emptyDataSource != nil && ((emptyDataSource?.cl_emptyViewOffset(self)) != nil) {
	offset = (emptyDataSource?.cl_emptyViewOffset(self))!
}
```

* 使用Protocol
```swift
class CLBaseTableView: UITableView, CLEmptyDataSource {
override init(frame: CGRect, style: UITableView.Style) {
		super.init(frame: frame, style: style)
		
		self.emptyDataSource = self
	}
	//MARK: - CLEmptyDataSource
	/// 空数据时设置回调UIView
	func cl_emptyViewDataSource(_ scrollView: UIScrollView) -> UIView? {
		let view = CLEmptyView.loadView()
		return view
	}
	
	/// 空数据UIView偏移设置回调
	func cl_emptyViewOffset(_ scrollView: UIScrollView) -> CGPoint? {
		return nil
	}
}
```