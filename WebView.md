自定义Web视图控制器，带进度条progress，动态显示标题title。

```swift
lazy var progressView: UIProgressView = {
	let view = UIProgressView.init()
	view.tintColor = CLColor.textSelected
	view.backgroundColor = CLColor.textNormal
	return view
}()

lazy var webView: WKWebView = {
	let view = WKWebView.init()
	view.backgroundColor = CLColor.viewColor
	view.scrollView.bounces = false
	view.isOpaque = false
	view.navigationDelegate = self
	return view
}()
```
```swift
webView.addObserver(self, forKeyPath: "estimatedProgress", options: .new, context: nil)
webView.addObserver(self, forKeyPath: "title", options: .new, context: nil)
```
```swift
deinit {
	webView.removeObserver(self, forKeyPath: "estimatedProgress")
	webView.removeObserver(self, forKeyPath: "title")
}
```
```swift
//MARK: - KVO的监听代理
override func observeValue(forKeyPath keyPath: String?, of object: Any?, change: [NSKeyValueChangeKey : Any]?, context: UnsafeMutableRawPointer?) {
	
	//  加载进度条
	if keyPath == "estimatedProgress" {
		if (object as? WKWebView) == webView {
			progressView.alpha = 1.0
			progressView.setProgress(Float(webView.estimatedProgress), animated: true)
			if webView.estimatedProgress >= 1.0 {
				UIView.animate(withDuration: 0.5, delay: 0.2, options: .curveEaseOut, animations: {
					self.progressView.alpha = 0.0
				}, completion: { (finish) in
					self.progressView.setProgress(0.0, animated: false)
				})
			}
		}
	}
	// 标题
	else if keyPath == "title" {
		if (object as? WKWebView) == webView {
			self.title = self.webView.title
		}
	}
}
```