# Hello, welcome to the Hangman Project. 

This is a basically a simple script that allows you to play Hangman on your computer. There are different language versions. You can identify different ones by the title. 

## How to setup your computer to be able to run the project

Firstly, you need to install Python3 for this project. To install it, download brew first. This will allow you to download Python easily and any other packages, if needed.

```https://brew.sh/```

Then go to your Terminal/CMD and install python.

```brew install python3```

Then, you will need to install a virtual environment. It will allow you to create a separate place for your project and if you mess up something with the packages etc., you can just delete it without any problem.

```pip3 install virtualenv```

Now you need to create a virtual environment for your project. You do it by typing this:

```python3 -m venv name_of_env```

You can change the name of the environment to whatever you like. Remember that the folder will create in the directory that you are currently located. Now to activate and enter the virtual environment state, type this:

```source name_of_env/bin/activate```

Now, you will see the name of your venv on the left. That's how you know that it worked! If you need any additional packages you can use this:

```pip install package_name```

Okay so that's how it basically works, it's pretty simple. If you want to use this project you just clone it to your repository by using this command:

```git clone https://github.com/kemblan/hangman```

It will download to your computer! Okay, so you have downloaded all of the files. Now, you just have to modify the files however you want by opening them in any text editor like Sublime Text or Atom. After you are done with the file, go to your Terminal/CMD again and type this.

```git add name_of_the_file_you_have_changed```

and then:

``` git commit -m "Your message here to be seen on github with the change```

and lastly to send it to the server:

```git push```

## How to run the project

After you cloned the files to your computer, to run them go to the folder with the files using 'cd' command and  type it in the Terminal/CMD:

```python3 name_of_the_file```


Source : https://chrishyland.github.io/setting-up-python/







