代理协议protocol，实现optional可选方法

```swift
/// protocol代理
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