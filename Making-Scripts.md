<h1>Introduction to making scripts</h1>
<h3>Starting off</h2>
<p>
First off, you want to make a new folder in res/scripts/ and call it your script's name
Make a new file in that folder, call it "index.py",
Nice! now you have a empty script, you can start off with making a simple print
</p>

```py
print("Hello World!")
```

<p>
Now, if you get a message, The script wont work/start, well that's because we haven't added it to the config yet
to do that, Go into your config.jsonc file, add your script in like this
</p>

```jsonc
"scripts": {
   // false means its disabled, if it's true, then it's enabled
   "script_not_by_me": false, // don't forget to add the semicolon at the previous script whenever u put a new script name here
   "my_epic_script": true
}
```

<h3>Not working still?</h2>
<p>If your script still doesn't work/start, make sure the value is true, you have saved both of the files, have got a message</p>