## red won't run?

 *  are you running latest version?
	* stable version is old
	* many problems have been fixed since then
	* is it copied to a path that can be found?


* you've downloaded latest from https://www.red-lang.org/p/download.html
	* or
* you've cloned or downloaded source from https://github.com/red/red 
	*  and Rebol and built the gui console following the instructions there.


the first time you run precompiled red, it will take some seconds 
to compile its own shared lib and configure. 

on windows,
 the default is the gui-console unless you include `--cli` option.


 * which Operating System?
	* windows, has your Anti-Virus quarantined the program?
		*	exclude the config directory and your work dir
	
	* linux, including using newer wine or some virtual machine
		* installed 32bit libs? is gtk available?
		 	see: https://www.red-lang.org/p/download.html
		 	
	* Mac, newer versions as of 2020 require all programs of 64 bit
		* red is 32 bit at this time so needs a virtual solution

	see: unofficial prepared docker/vm, some may work for any OS too
		```
		https://github.com/red/red/wiki/[LINKS]-Unofficial-Red-images
		https://gist.github.com/refaktor/d05d550d20fb882c74c70104fd929bfb
		https://github.com/otobrglez/compression-puzzle/pull/39/files
		https://github.com/Gcenx/WineskinServer
		```


## red still won't run
	*	does red --cli work?
	*	have previous versions worked?
	* run red from a terminal to see any error messages
	* check event log for errors

 * windows 7 thru 10 & 11 64bit or 32 bit,
 *  older windows like Xp and win7 no longer officially supported or tested.
 * if only the gui console or your compiled programs fail:  run dxdiag
	*	using old computer with limited gpu?
	*  dxdiag version should be 11 or greater to run the gui console.
	*     update drivers or video card, install SP1 from microsoft.
	*	sorry, you might be stuck running older version pre 2021 or cli only
	*   but you may be able to compile for windows for GDI+, before DirectX D2D.
	* see: [red/issues/GUI console doesn't start #5073](https://github.com/red/red/issues/5073)

--

for more assistance and to join the community:
 browse [gitter red/welcome](https://gitter.im/red/red/welcome) or help chat channels

```
	the game of 20 questions is really no fun for anyone.
	* what is your OS?
	* which red did you try to run?
	* have you tried:  red --cli
	* has your AV quarantined the executable?
	* are you able to try another computer?
	* for Mac and linux users, red only works in 32 bit mode.
		* Mac users can run a docker or VM
		* linux users can usually install 32 bit libs
		* 	see: the download page

	* does help work in the REPL console?
	* a different OS or a problem not mentioned above?
```



diagram needs newer browser?
```mermaid
graph TD
   A(red <br>not working) --> B{windows Anti Virus?}
   B -->|No| H()
   B -->|Yes| C{?} -->|Yes| G()
   C -->|No| D{?} -->|Yes| I()
   D -->|No| F(S)
```


<img SEO="red wont run, red won't run, problem running red, error red.exe, why red disappear, red checklist">