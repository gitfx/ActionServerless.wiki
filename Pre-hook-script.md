Pre-hook script is just normal Bash shell script located in the same folder with the function program file, you may use the pre-hook script to:
* do some preparation or set up environment before running the function program
* install dependencies for those languages that we haven't supported dependency installation at present

The only point you should care is the pre-hook script's name, it is the name of the function program file appended a `.sh` suffix. For example, if there's a function program file named `func.py`, its corresponding pre-hook script's name should be `func.py.sh`. 

You can find a test case example [here](https://github.com/gitx-io/ActionServerless/blob/master/test/func_samples/test_pre_hook.py.sh). The script `test_pre_hook.py.sh` is a pre-hook script for the function program [test_pre_hook.py](https://github.com/gitx-io/ActionServerless/blob/master/test/func_samples/test_pre_hook.py). We just use these two programs to test the pre-hook feature.

We also support Bash to create a serverless service, [see here](https://github.com/gitx-io/ActionServerless/blob/master/test/func_samples/function.sh). But it's unnecessary to write an additional pre-hook script for Bash functions, you can just write all of it in the function code. Even you wrote a pre-hook script for Bash functions, it won't be executed.