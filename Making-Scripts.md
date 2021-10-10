<html>
   <body>
      <h1>Introduction to making scripts</h1>
      <h2> Starting off </h2>
      <p>First off, you want to make a new folder in res/scripts/ and call it your script's name
         Make a new file in that folder, call it "index.py",
         Nice! now you have a empty script, you can start off with making a simple print
      </p>
      ```py
      # this just prints Hello World to the terminal/python console, it doesn't do anything other than that
      print("Hello World!")
      ```
      <p>Now, if you get a message, The script wont work/start, well that's because we haven't added it to the config yet
         to do that, Go into your config.jsonc file, add your script in like this
      </p>
      ```jsonc
      "scripts": {
      // false means its disabled, if it's true, then it's enabled
      "my_epic_script": true
      }
      ```
      <h2>Not working?</h2>
      <p>If your script still doesn't work/start, make sure the value is true, you have saved both file
      <p>
   </body>
</html>