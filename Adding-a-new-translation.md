# Instructions for adding a new translation

1. **Create a Github account.**  [Here](https://guides.github.com/activities/hello-world/) is a 10-minute tutorial on all the Git knowledge you'll need to be able to submit your own translations.
1. **Create a branch of UTSU** on your Github account.  You can make any changes you want to this branch before merging them back into the main UTSU project on my account.  You should be able to make all the changes you need using just the native text editor on the Github website--no need to use the command line!
1. **Add new translations.**  All messages and translations for UTSU are stored in a single message directory at [src/main/resources/messages](https://github.com/titinko/utsu/tree/master/src/main/resources/messages).  To start the translation process, look at one of the existing .properties files and make a copy of it in your language of choice.  Each properties file contains a short description + a translated version of each message.  If you're fluent in English, you can start by looking at [messages_en.properties](https://github.com/titinko/utsu/blob/master/src/main/resources/messages/messages_en.properties).  _Note:_ Please make sure your new .properties file is written in Unicode!
1. **Modify existing translations.** If you want to change an existing translation, look at the .properties file for your chosen language and make the changes you want using Github's text editor.  Don't worry about overwriting/losing old translations, since Github will keep track of them for you.
1. **Submit a pull request** containing your new .properties file and/or any changes you make to existing .properties files.  I'll check it over for any issues, then add the new language to UTSU's language chooser.  You'll be listed as an official contributor to the project!
1. **Check back every now and then**, as I will sometimes add new message types to messages_en.properties.  (If no translation in the chosen language exists for these messages, UTSU will show the English versions by default.)

# FAQ

**Do I need to contact you before submitting a translation?**<br>
lol nope, just go ahead and do it

**What languages am I allowed to make translations for?**<br>
I'll accept translations for any language that has an official [locale code](https://www.oracle.com/technetwork/java/javase/java8locales-2095355.html).

**What if I want to translate to another variant of the same language?  (such as simplified vs. traditional Chinese)**<br>
You can absolutely do that!  Just make sure your .properties file has the region code of the language as well as the language code.  For example, translations in Chinese (simplified) are in [messages_zh_CN.properties](https://github.com/titinko/utsu/blob/master/src/main/resources/messages/messages_zh_CN.properties) while translations in Chinese (traditional) are in [messages_zh_TW.properties](https://github.com/titinko/utsu/blob/master/src/main/resources/messages/messages_zh_TW.properties)

**Is there any way to add translations without making a Github account?**<br>
Sure!  If you don't feel comfortable using Git and making pull requests, you can just look at a list of messages [here](https://github.com/titinko/utsu/blob/master/src/main/resources/messages/messages_en.properties), translate everything, and directly message me those translations.  I can take care of adding them to the Github project, but keep in mind that if you do this, Github won't list you as an official contributor!

**What do I do if I think an existing translation is wrong?**<br>
Make a pull request fixing the error and explaining why the new translation is better.  The only screening for translations I do is checking them on Google translate, so I'll probably accept your changes without question.

**Why does everything have to be in Unicode?  Github doesn't render Unicode properly!**<br>
Java's native encoding is Unicode and making the translation system support multiple encodings is tricky.

**I have another question!**<br>
Message me on Github or on Uta-forum.  Thanks for offering to help!