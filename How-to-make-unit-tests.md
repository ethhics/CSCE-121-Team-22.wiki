Unit tests! These are magical little programs that test everything for bugs. They are useful because it is super easy to tell if something doesn't work.
# How do you make a unit test?
Well, it's rather simple. Every time you make a `src/something.cpp` file, make a `src/test/something_test.cpp` file. Include the things you needed to in the first file, and then come up with some code that tests all the public aspects of the file. Everything that something outside the file can access or execute needs to be tested. Have a calculator? Run some calculations. Making a window? Draw some things on it. If it works, you're done.
# When do you run the tests?
When you first create it, and every time you change the file it's testing. Code doesn't magically stop working if you leave it alone!
# How do you run the tests?
Type `make test` to compile the tests. Then run the corresponding executable in the bin folder.
# Do you need to change the tests?
Only if you change what's public in the original file. If the test doesn't check something, we can't be certain that that feature is bug-free!