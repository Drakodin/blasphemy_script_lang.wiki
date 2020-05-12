# FAQ and Code Clarifications
By the title, this is where you will find a list of questions that I've seen and clarifications needed when this repository was private. Any others will be added as updates continue.

## FAQ
**Q:** Do I need to write on separate lines/use style choices?

**A:** No. Not even the code fits Java styling choices. You can effectively write everything on one line and interpreter won't care. There are few mappings that contain a semblance of Java style, but that's just to make the exported *a little bit* easier to read.

**Q:** Are there bugs?

**A:** What do you think? Of course there are! Though I usually bug test before every release, there's always something that slips by. I know of one right now that I need to fix! (Dated: 5/12/2020)

**Q:** What happens if I don't type a keyword correctly?

**A:** Well. The interpreter simply checks the lex if that word is in there. Otherwise, it outputs exactly what it sees. That's how using ```>>>``` can easily be messed up if one types ```>>``` because instead of a semi-colon, you get ">>" in the Java export...and that's not proper syntax, leading to compile errors. 

Concise answer: If you type something wrong, you might get a syntax error in the Java export, leading to compilation problems.

**Q:** Can I help?

**A:** Sure! But wait till the version number says "V1.0.0". That's the moment in which I stop working as much on the language as it's effectively complete until further notice.

## Clarifications
* All files must end with the "endfile" or "end" keywords. Otherwise, you risk compilation errors. From the current design, "endfile" can be used in the middle of **.blsp** files since all it does is map to "\\n}".
* There is a bit of bias when it came to writing terminal commands. I work on a Windows OS computer so Batch was what I wrote first. I'm working on the Bash script. Right now, if you're on Unix-like architectures, the **.blsp** file must exist inside the **same** directory as the Python entry point and the only response you will get is the ***export*** equivalent on Windows.
* Do not use the "add_to_lang" method in the "lex.py" file. It won't work. I'm going to remove it in later updates. *Might have been just lazy and didn't do it...*