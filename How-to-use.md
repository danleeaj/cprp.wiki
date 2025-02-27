Welcome to this very brief how to on `cprp` (pronounced 'copyrepo')!

You have a local directory containing code, lets say Python, and you want to get an idea of what all this code is doing. LLMs! Lets just dump it to Claude, or ChatGPT, or DeepSeek, and let them explain it to us. However, it would take a) take a lot of copy-pasting and clicking-and-dragging to get all the .py files to the LLM, and b) it has no information on the directory structure. This tool's goal is to make this portion a lot more easier.

### Installation

First, install `cprp`:

```
pip install cprp
```

### Usage

Then, after installation is complete (fingers crossed no errors occur), in your terminal, either traverse to your directory of interest, or copy its path:

```
cprp /Users/my_profile/mystery_directory_containing_code
```

Once, you do this, you will get the directory structure, as well as all the code printed out. However, you will notice that you suddenly have a very, very heavy clipboard. This is because it is now also copied to your clipboard (I apologize for any inconvenience caused by this feature wiping what you had on your keyboard).

Now all you have to do is go to your favorite LLM, paste this information in there, and ask away!