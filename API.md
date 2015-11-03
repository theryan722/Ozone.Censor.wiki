This page will show you how to use the library.

There are 5 methods in Ozone.Censor.Core:

* GetBannedWords
* SetBannedWords
* SetCensorWord
* GetCensorWord
* CensorString

**GetBannedWords** returns the list of banned words, while **SetBannedWords** sets the list of banned words. **SetCensorWord** sets the text that is used to replace censored words, while **GetCensorWord** returns the current text that is being used to replace censored words. Finally, the main method, **CensorString** takes a string, and returns it with any banned words replaced with a customizable censor word.