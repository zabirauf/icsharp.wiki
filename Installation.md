# Installation from sources on Windows

## Requirements
* Git
* Jupyter
* Visual Studio

## Compile ICsharp

Get the sources from Github:

    git clone https://github.com/zabirauf/icsharp

Open the solution `iCSharp.sln` in Visual Studio.
Switch the configuration to Release. Build the Solution.

## Add ICsharp to the kernel list.
Open the file `csharp/kernel.json`.
Modify the `<INSTALL_PATH>` in the following line to match the PATH were you compiled ICsharp:

    "argv": ["<INSTALL_PATH>/icsharp/Kernel/bin/Release/iCSharp.Kernel.exe", "{connection_file}"],

Inside the `icsharp` directory containing the code, run:

    jupyter kernelspec install csharp

This command copies the `csharp` directory in your `ProgramData\Jupyter\kernels\` where Jupyter looks for kernels.
Check that `csharp` is listed in:

    jupyter kernelspec list

Now just launch `jupyter notebook` and `C#` will be available in the Kernel list once you opened a notebook.