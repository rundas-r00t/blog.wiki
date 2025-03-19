from the last entry, we were able to answer 3 of the 6 questions for the "The Book" Forensics challenge using `strings` and `grep` . offline, i was able to get Volatility3 installed into a virtual environment, by creating  new environment variables that are stored in `.zshrc`, as well as using that variable to run a custom bash command `vol` so that i run the commands easily from the command-line without needing to fire up a `venv` . if you need instructions on how to do that, please look at the prior post  [found here](https://github.com/rundas-r00t/blog/wiki/20250317-%E2%80%90-CyberSkyline-CtF's-(part-2)).

the 3 remaining questions are: `what is the full filepath and file of the file in interest?` , `what is the real name of 'cloud'?` , and `what is the password of the currently logged-in user?`

before we run Volatility, let's `mkdir` a folder and cd to it

` mkdir vol-files; cd vol-files `

now that we have Volatility, let's try a handy-dandy bash loop that will give us a bunch of files of different plugins:

`[~/../memdump/vol-files]$  `  `for plugin in windows.netscan.NetScan windows.pstree.PsTree windows.pslist.PsList windows.cmdline.CmdLine windows.filescan.FileScan windows.dlllist.DllList; do vol -q -f ../memdump.mem $plugin > $plugin.dump.txt; done`




<details>
  <summary>Click to reveal</summary>



</details>