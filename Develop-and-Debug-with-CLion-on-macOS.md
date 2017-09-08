# Requirement
* CLion: Use CMU student email to get 1-year free access to [CLion Professional Edition](https://www.jetbrains.com/student/) 
* Xcode: You may need to update your Xcode to 8.x, check out [here](https://developer.apple.com/download/more/?q=xcode)

# Setup
* In CLion, select **Check out from version control (GitHub)**, clone peloton repository.
* Set environment variable for CMake: `LLVM_DIR=/usr/local/Cellar/llvm@3.7/3.7.1/lib/llvm-3.7` (should be the result of `llvm-config-3.7 --prefix`)
* You can either follow [Installation](https://github.com/cmu-db/peloton/wiki/Installation) or run the `peloton-bin` target with CLion.

# Debug
* Run with [lldb](https://lldb.llvm.org/tutorial.html) in terminal.