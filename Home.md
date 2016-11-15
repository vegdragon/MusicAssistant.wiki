# Tools
* [Sonic Visualiser](http://www.sonicvisualiser.org/download.html)<br>
  Pitch detection & Chord analysis plugins are available.


# iOS Development Q&A
#### [Official Guide](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/Closures.html#//apple_ref/doc/uid/TP40014097-CH11-ID94)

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
[Interacting with C++ classes from Swift](http://stackoverflow.com/questions/35229149/interacting-with-c-classes-from-swift)<br>
[C++ and Swift in Xcode Part 1](https://www.ikiapps.com/experiences/2016/01/01/cpp-in-xcode-part-1)

#### Call swift function from C++
[Reference](http://tech.rishitnandan.com/posts/102876/call_swift_func_from_c_with_EXC_BAD_ACCESS_)<br>
ViewController.swift
```
    override func viewDidLoad() {
        super.viewDidLoad()
        
        let closure: () -> Void = testfunc;
        RegisterCallBack(closure)
    }

    func testfunc(){
        print("test func in view contriller ");
    }
```
ObjCtoCPlusPlus.mm
```
extern "C" {
    typedef void (^SwiftCallbackFunc)();
    SwiftCallbackFunc swiftFunc;

    void RegisterCallBack(void (^closure)()){
        swiftFunc = closure;
        printf("function pointer 0x%x \n", (void*) swiftFunc);
        swiftFunc();  //works well
    }
}
```
MusicAnalyzer.cpp
```
void MusicAnalyzer::musicListener (pitch_idx_t detectedIdx, int pitchCounter, Pitch & pitchNode)
{
	PitchDictionary pd;
	if (pitchCounter > 5)
	{
		printf ("Detected Note(%s) %d times.\n", pd.indexToPitchName(detectedIdx), pitchCounter);
		printf ("PitchNode Statistics: %.2lf(%.2lf\%), %.2lf(%.2lf\%), %.2lf(%.2lf\%), %.2lf(%.2lf\%)\n",
				pitchNode._avgNegativeDeviation, pitchNode.avgNegDeviationPercentage(),
				pitchNode._avgPositiveDeviation, pitchNode.avgPosDeviationPercentage(),
				pitchNode._maxNegativeDeviation, pitchNode.maxNegDeviationPercentage(),
				pitchNode._maxPositiveDeviation, pitchNode.maxPosDeviationPercentage()
				);
        
        typedef void (^SwiftCallbackFunc)();
        extern SwiftCallbackFunc swiftFunc;

        swiftFunc();
	}
}
```
#### How to pass a c++ struct to a Swift struct
[Pass C struct to Swift](http://stackoverflow.com/questions/31496905/pass-array-of-structs-from-c-to-swift)

#### [How to set & get value of pointer in Swift](http://stackoverflow.com/questions/25660299/how-to-set-get-value-of-pointer-swift)
```
func work (p: UnsafeMutablePointer<Float>) {
    if p != nil {
      p.memory = 10
    }
    println(p)
    println(p.memory)
  }

var f: Float = 0.0
var fPointer: UnsafeMutablePointer<Float> = UnsafeMutablePointer.alloc(1)

work(&f)
work(fPointer)
fPointer.dealloc(1)
```
#### Pass a String pointer from C to Swift
[Ref](http://stackoverflow.com/questions/34119389/swift-pointer-to-pointer-to-const-char-parameter)
```
// Function to convert your type - UnsafeMutablePointer<UnsafePointer<Int8>>
func stringFromYourType(cStringPointer: UnsafeMutablePointer<UnsafePointer<Int8>>) -> String? {
    guard let string = String.fromCString(cStringPointer.memory) else { return nil }
    return string
}

// Create your type
let swiftString = "I'm a swift string"
var pointer = swiftString.nulTerminatedUTF8.withUnsafeBufferPointer { UnsafePointer<Int8>($0.baseAddress) }

// Convert it back
var newSwiftString = stringFromYourType(&pointer) // &pointer is equivalent to (char **)
```

# Troubleshooting
#### Build error: "expected unqualified-id"
In C++ file, I included an ObjectC header. @end will cause this error.

#### Build error: "XXXXXXXX requires a provisioning profile. Select a provisioning profile in the Target Editor. Code signing is required for product type 'Application' in SDK 'iOS 10.0'"
1. build setting
2. general
3. "Automatically manage signing"
4. Select a team