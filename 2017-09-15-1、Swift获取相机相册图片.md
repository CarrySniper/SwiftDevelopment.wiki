#### 弹出框说明
```swift
        weak var weakSelf = self
        let alertController = UIAlertController(title: "选择图片", message: "需要获取相机或相册使用权限", preferredStyle: UIAlertControllerStyle.actionSheet)
        let cancelAction = UIAlertAction(title: "取消", style: .cancel, handler: {
            (action: UIAlertAction) -> Void in
            /**
             写取消后操作
             */
        })
        
        let cameraAction = UIAlertAction(title: "拍照获取", style: .default, handler: {
            (action: UIAlertAction) -> Void in
            
            weakSelf?.alertAction(action: action)
        })
        let albumAction = UIAlertAction(title: "相册选择", style: .default, handler: {
            (action: UIAlertAction) -> Void in
            
            weakSelf?.alertAction(action: action)
        })
        
        //判断是否支持相机
        if UIImagePickerController.isSourceTypeAvailable(.camera) {
            alertController.addAction(cameraAction)
        }
        
        alertController.addAction(albumAction)
        alertController.addAction(cancelAction)
        self.present(alertController, animated: true, completion: nil)
```

#### 图片来源选择
```swift
    private func alertAction(action: UIAlertAction) {
        let imagePicker = UIImagePickerController()
        imagePicker.delegate = self
        if action.title == "拍照获取" {
            imagePicker.sourceType = .camera
        }else if action.title == "相册选择" {
            imagePicker.sourceType = .photoLibrary
            
        }
        self.present(imagePicker, animated: true, completion: nil)
    }
    
    func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [String : Any]) {
        
        let imagePickerc = info[UIImagePickerControllerOriginalImage] as! UIImage
        avatar.image = imagePickerc
        self.dismiss(animated: true, completion: nil)        
    }
```