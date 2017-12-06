List the things that we want to do after the end of the semester during the code clean-up week:

* Make everything `enum class` [Andy]
* Remove hacky "# of threads + 3" [Rohit]
* Network Layer clean-up [Tianyu, Tianyi] 
* Unify logging thread pool and worker thread pool [Tianyi]
* Change the variable name `catalog_ptr` to `storage_manager_ptr` in Codegen [Tony]
* Introduce better Java testing for script/jdbc (maybe JUnit) [Tianyu]
* `sqrt`, `ceil`, `pow`, `exp`, and many other mathematical functions have LLVM intrinsic implementations that may be faster than calling into C++ [Prashanth]
* Remove redundant `Transaction` pointer argument for compiled plans; can be obtained from provided `ExecutorContext` argument [Prashanth]
* Create a script for updating the file header copyright and apply it [Tony]
* Redesign thread pool class and eliminate one of the two different classes in the code base now [Tianyu]
* Figure out a way to eliminate singletons (dependency injection vs. manual passing of objects) [Tianyu]
* Figure out what we want to do about settings/settings.cpp [Tianyu]