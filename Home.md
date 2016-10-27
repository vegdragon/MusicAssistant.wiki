# iOS Development Q&A

#### Update data from thread to UI
[performSelectorOnMainThread vs. dispatch_async](https://blackpixel.com/writing/2013/11/performselectoronmainthread-vs-dispatch-async.html)

#### Sample codes
[iOS Sample Codes](https://developer.apple.com/library/content/navigation/#section=Resource%20Types&topic=Sample%20Code)

#### AudioQueueTools
[AudioQueueTools](https://developer.apple.com/library/content/samplecode/AudioQueueTools/Introduction/Intro.html#//apple_ref/doc/uid/DTS10004380)

#### How to update detected pitch to UI
[iOS多线程编程之NSOperation和NSOperationQueue的使用](http://blog.csdn.net/totogo2010/article/details/8013316)

#### Call swift functions from C++
In the main.swift,
```
func DataCallback()->Void {
    println("DataCalback called")
}
```
If you are using Swift 2 on Xcode7, global functions can be automatically converted to C-function pointers, just write it as: 
```
RegisterCallBack(DataCallback)
```
[Reference](https://forums.developer.apple.com/thread/13653)

### Wrap C++ class to Swift
[Interacting with C++ classes from Swift](http://stackoverflow.com/questions/35229149/interacting-with-c-classes-from-swift)