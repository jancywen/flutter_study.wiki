### 添加依赖

```
dev_dependencies:
  json_model: ^0.0.2
  build_runner: ^1.0.0
  json_serializable: ^2.0.0
```
### 获取依赖包
```
flutter packages get
```

### 使用
* 在工程根目录下创建一个名为 "jsons" 的目录;
* 创建或拷贝Json文件到"jsons" 目录中 ;
* 运行 pub run json_model (Dart VM工程)or flutter packages pub run json_model(Flutter中) 命令生成Dart model类，生成的文件默认在"lib/models"目录下
