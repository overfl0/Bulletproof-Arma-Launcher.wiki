# Create your own Launcher

## Get the Virtual Machine
So first, you are highly recommended to download and use the [Bulletproof-Build-Environment](https://github.com/overfl0/Bulletproof-Build-Environment) because it will greatly simplify your work by automating the steps of getting everything in the right versions.

Also, you will have a full control over python and all its dependencies, which may contribute to the size of the generated executable.

## Create a directory for your launcher resources
So, after you have created the virtual machine and pulled the code of Bulletproof-Arma-Launcher by running the script in `C:\`, go to:
`C:\Bulletproof\resources` and create your own directory for your own launcher. It will contain resources like images, fonts, configuration and much more.

You actually have two ways of keeping track of changes:

1. Fork the whole repository, create your own branch, create the directory and update `.gitignore` accordingly.
2. Do not modify `.gitignore`, create the directory and make it a separate git repository that only contains what is in `Bulletproof\resources\yournamehere`.

Note: You can copy files from either `tacbf` or `frontline` and modify them to customize your launcher.

## Select your launcher as the current one
Copy `Bulletproof\src\launcher_config\config\select_sample.py` to `select_sample.py` and replace the `config_dir` value with the name of the directory you've created above.

## Run the launcher
Run `src\launcher.py` from Eclipse/LiClipse/whatever you want to use.
Use `build.bat` to build your launcher and create a working exe.
