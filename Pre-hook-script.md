Pre-hook script is just normal Bash shell script located in the same folder with the function program file, you may use the pre-hook script to:
* do some preparation or set up environment before running the function program
* Install dependencies for the function program in a language's dependency installation that we haven't support yet at present

The only point you should care is the pre-hook script's name, it starts with the same name with the function program file and ends with a `.sh` suffix. For example, the function program file named `func.py`, its corresponding pre-hook script's name should be `func.py.sh`. 

You can find a test case example [here](https://github.com/gitx-io/ActionServerless/blob/master/test/func_samples/test_pre_hook.py.sh). The script `test_pre_hook.py.sh` is a pre-hook script for the function program [test_pre_hook.py](https://github.com/gitx-io/ActionServerless/blob/master/test/func_samples/test_pre_hook.py). We just use these two programs to test the pre-hook feature.