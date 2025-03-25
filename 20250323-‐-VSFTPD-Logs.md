# VSFTPD Logs


video walkthrough here: https://rumble.com/v6r2zb2-rundas-gets-r00t-sunday-ctfs.html


first let's make a new directory, cd to it, and download the log file:

`mkdir vsftpd; cd vsftpd` then `r-click-->save as` on the link and choose the directory.

let's start with some quick prelim investigation

`file vsftpd.log`

`exiftool vsftpd.log`


![image](https://github.com/user-attachments/assets/45e3a37a-bc4d-4105-880b-25cb29a1151f)


nothing super surprising here. let's continue with `head`

`head vsftpd.log`

![image](https://github.com/user-attachments/assets/94f69876-e2d5-43b9-a776-c11e9b8e7bdb)

Question 1: what is the IP address that 'ftpuser' use to first log-in from?

let's head and grep and see if we can easily answer this question:


<details>
  <summary>SPOILER</summary>

`head vsftpd.log | grep 'ftpuser'`

![image](https://github.com/user-attachments/assets/54b2d246-5f76-49f0-9574-ab10806506ab)


</details>

so there we go! nice. Question 2 is "what is the first directory that ftpuser created? well, we can clearly see that in the above screenshot, so Question 2 is trivial.

<details>
  <summary>SPOILER</summary>


</details>


<details>
  <summary>SPOILER</summary>


</details>


<details>
  <summary>SPOILER</summary>


</details>


<details>
  <summary>SPOILER</summary>


</details>


<details>
  <summary>SPOILER</summary>


</details>


<details>
  <summary>SPOILER</summary>


</details>







