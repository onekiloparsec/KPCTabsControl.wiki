**Adding KPCTabsControl to your project is simple**: Just choose whichever method you're most comfortable with and follow the instructions below.

## Using CocoaPods

The easiest way to integrate KPCTabsControl in your project is to use [CocoaPods](http://cocoapods.org/):

1. Add the following line to your `Podfile`:

    ````ruby
    pod "KPCTabsControl"
    ````

2. In your project directory, run `pod update`
3. You should now be able to add `#import <KPCTabsControl/KPCTabsControl.h>` to any of your target's source files and begin using KPCTabsControl!

## Manually from source

If you don't want to use CocoaPods, you can add KPCTabsControl's source directly to your project.

1. Add KPCTabsControl to your project as a Git submodule

    ````
    $ cd MyXcodeProjectFolder
    $ git submodule add https://github.com/onekiloparsec/KPCTabsControl.git Vendor/KPCTabsControl
    $ git commit -m "Add KPCTabsControl submodule"
    ````
2. Drag `Vendor/KPCTabsControl/KPCTabsControl.h` into your Xcode project, and ensure that you add it to the targets that you wish to use it with.
3. You should now be able to add `#import "KPCTabsControl.h"` to any of your target's source files and begin using KPCTabsControl!
