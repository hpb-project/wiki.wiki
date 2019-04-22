# Xcode Integration

## 1 Integration Instructions

Since the underlying algorithm of the HPB main network is identical to that of Ethereum, one can apply the Ethereum algorithm to HPB development. Those familiar with Ethereum are aware that Ethereum provides its users with a library of [Chinese Documentation for Web3.js API](), so as for its users to implement blockchain DApp development by means of js codes. 

For iOS users, however, not only are js codes difficult to access, they are very complicated to use as well. To solve this problem, we found a library of [web3swift]() implemented in swift codes, with the help of which we can use the swift language in HPB development, making the whole process easier. This chapter is a detailed introduction to HPB Wallet development based on this library.  

## 2 Xcode Setting

### 2.1 Development Environment

- iOS 9.0 or higher version 
- Xcode 9 or higher version
- Developing language: swift4.1

### 2.2 Xcode Setting

Use cocoapods to import library files, for detailed installation steps, [click here][3].

##### 1. Create Podfile

```
touch Podfile
```



![创建Podfile][image-1]



##### 2.  Use CocoaPods to install web3swift

Currently HPB Wallet uses web3swift 0.7.0 version, based on which further explanation will be conducted.

```
platform :ios, '9.0'

target '<Your Target Name>' do
    use_frameworks!
    pod 'web3swift', '~> 0.7.0'
end
```

![pod][image-2]

Enter the following command in the folder where Podfile is located:

```
pod install 
```

##### 3. Start Project after Successful Import of Files

Import header file where it is used.

![导入][image-3]



### 2.3 Problems with CocoaPods

- pod search can not find a class library solution (class library not found)

（1）Execute pod setup

（2）Delete the file named search\_index.json under the folder \~/Library/Caches/CocoaPods

```
The following file will be created after successful pod setup~/Library/Caches/CocoaPods/search_index.json。
Enter rm ~/Library/Caches/CocoaPods/search_index.json
Enter pod search after completion of delete.
```

（3）Execute pod search





With the web3swift library installed, we will explain how to create an HPB Wallet.

[3]: http://www.code4app.com/article/cocoapods-install-usage
[image-1]: https://upload-images.jianshu.io/upload_images/4249667-d61eebceb60da583.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/800
[image-2]: https://upload-images.jianshu.io/upload_images/4249667-df584573b1e6aa09.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/800
[image-3]: https://upload-images.jianshu.io/upload_images/4249667-e20a6580e6a21d4a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/800