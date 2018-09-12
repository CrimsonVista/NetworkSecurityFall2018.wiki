# Getting Started with Playground

## Environment Setup

You will need python3 and the venv module. On Debian-like systems, you may need to `apt-get install` both `python3` and `python3-venv`.

Once you have these packages, setup a virtual environment for python and playground:

    `mkdir _some-directory
    python3 -m venv _some-directory_`

What this does is copy python and the python libraries into the created directory. You can now install packages (such as Playground) without polluting your global namespace.

But you have to activate this python environment to use it. There is a helpful script called activate. But it cannot be run directly, instead it must be sourced.

`source _some-directory_/bin/activate`

You should see a modification to your prompt indicating that the environment is activated. 

## Install Playground

I recommend that you clone playground and then install it using `pip install -e`. The reason is, I am not bumping the version every time I make a fix in Playground. If you install it directly from git, it won't reinstall correctly when I make fixes.

Also, your environment might need the `wheel` package. Here is the full set of commands.

`pip install wheel`
`git clone https://github.com/CrimsonVista/Playground3.git`
`pip install -e _path_to_playground_`



