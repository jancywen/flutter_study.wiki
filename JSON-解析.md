由于 Flutter 不支持运行时反射，JSON 解析完全是手动的。
所谓手动解析，是指使用 dart:convert 库中内置的 JSON 解码器，将 JSON 字符串解析成自定义对象的过程。使用这种方式，我们需要先将 JSON 字符串传递给 JSON.decode 方法解析成一个 Map，然后把这个 Map 传给自定义的类，进行相关属性的赋值。

下面动手解析一个用户的信息

首先，我们根据 JSON 结构定义  User类，并创建一个工厂类，来处理 User 类属性成员与 JSON 字典对象的值之间的映射关系：
```
class User {
  String id,
    nickname,
    mobile, 
    avatar;
  //构造方法
  User({this.id, this.nickname, this.mobile, this.avatar});
  //JSON解析工厂类，使用字典数据为对象初始化赋值
  factory User.fromJson(Map<String, dynamic> json) => User(
    id: json["id"],
    nickname: json["userName"],
    mobile: json["mobile"],
    avatar: json["userIcon"],
  );
  // model --> map
  Map<String,dynamic> toJson() => {
    "id": id,
    "userName": nickname,
    "mobile": mobile,
    "userIcon": avatar,
  };

}
```
数据解析类创建好了，剩下的事情就相对简单了，我们只需要把 JSON 文本通过 JSON.decode 方法转换成 Map，然后把它交给 User 的工厂类 fromJson 方法，即可完成 User 对象的解析：
```
loadUser() { 
  
String jsonString = '''
{
  "id":"123",
  "userName":"张三",
  "mobile" : "152****3858",
  "avatar": "https://****.png"
}
''';
  //jsonString为JSON文本 
  final jsonResponse = json.decode(jsonString); 
  User user = User.fromJson(jsonResponse); 
}
```
项目中往往会碰到**嵌套对象属性**情况，
```
String jsonString = '''
{
  "id":"123",
  "userName":"张三",
  "mobile" : "152****3858",
  "avatar": "https://****.png"
  "dog": {
    "name": "黑虎",
    "age" : 2
  }
};
```
面对这种情况，我们需要为每一个非基本类型属性创建一个解析类。
```

class Dog {
  //Teacher的名字与年龄
  String name;
  int age;
  //构造方法
  Dog({this.name,this.age});
  //JSON解析工厂类，使用字典数据为对象初始化赋值
  factory Dog.fromJson(Map<String, dynamic> json){
    return Dog(
        name : json['name'],
        age : json ['age']
    );
  }, 
  Map<String, dynamic> toJson() => {
    "name": name,
    "age": age,
  }
}
```
然后，我们只需要在 User 类中，增加 dog 属性及对应的 JSON 映射规则即可：
```
class User {
  String id,
    nickname,
    mobile, 
    avatar;
  Dog dog;

  //构造方法
  User({this.id, this.nickname, this.mobile, this.avatar, this.dog});
  //JSON解析工厂类，使用字典数据为对象初始化赋值
  factory User.fromJson(Map<String, dynamic> json) => User(
    id: json["id"],
    nickname: json["userName"],
    mobile: json["mobile"],
    avatar: json["userIcon"],
    dog: Dog.fromJson(json["dog"]),
  );
  // model --> map
  Map<String,dynamic> toJson() => {
    "id": id,
    "userName": nickname,
    "mobile": mobile,
    "userIcon": avatar,
    "dog": dog.toJson(),
  };
}
```
通过这种方法，无论对象有多复杂的非基本类型属性，我们都可以创建对应的解析类进行处理。

不过到现在为止，我们的 JSON 数据解析还是在主 Isolate 中完成。如果 JSON 的数据格式比较复杂，数据量又大，这种解析方式可能会造成短期 UI 无法响应。下面我们可以用 `compute` 函数优化一下
```flutter
static User parseUser(String content) {
  final jsonResponse = json.decode(content);
  User user = User.fromJson(jsonResponse);
  return user;
}
doSth() {
 ...
 //用compute函数将json解析放到新Isolate
 compute(parseUser,jsonString).then((user)=>print(user.dog.name));
}
```
通过 compute 的改造，我们就不用担心 JSON 解析时间过长阻塞 UI 响应了。

## json_model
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
