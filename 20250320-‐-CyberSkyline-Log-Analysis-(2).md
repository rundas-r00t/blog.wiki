# NginX Log Analysis

we are given an nginx log file `access.log` and are tasked to answer these questions:


1. How many different IP addresses reached the server?
2. How many requests yielded a 200 status?
3. How many requests yielded a 400 status?
4. What IP address rang at the doorbell?
5. What version of the Googlebot visited the website?
6. Which IP address attempted to exploit the shellshock vulnerability?
7. What was the most popular version of Firefox used for browsing the website?
8. What is the most common HTTP method used?
9. What is the second most common HTTP method used?
10. How many requests were for \x04\x01\x00P\xC6\xCE\x0Eu0\x00? 	

first, let's download the given file and do some prelim investigation:

<details>
  <summary>Click to reveal</summary>
** NOTE:** i renamed the file to `nginxaccess.log` so that it's more specific so i don't accidentally use a different file in the `log-analysis` folder.


`head nginxaccess.log`

![image](https://github.com/user-attachments/assets/c8eba1eb-653f-4d14-914f-e4504e6d1ab0)


`wc -l nginxaccess.log`

![image](https://github.com/user-attachments/assets/ffd3d28a-bd34-4834-873d-7a4d0340bb50)



</details>


ok so it's not too big. the first question asks about the number of different IP addresses. let's use `awk` and `sort -u` to see if we can get a unique list of IP's.

<details>
  <summary>Click to reveal</summary>


`awk '{print $1}' nginxaccess.log | sort -u > IPs.txt; cat IPs.txt  `

![image](https://github.com/user-attachments/assets/546ce2a4-c855-4f53-b50b-6f94fb766be6)


how may unique's do we have?

![image](https://github.com/user-attachments/assets/41c8d633-92a4-4352-b805-2fdb25496f76)


</details>

Nice.

next we need to look for Status 200's. sounds simple enough. let's try to `grep` those into a new file:



<details>
  <summary>Click to reveal</summary>

`grep "200" nginxaccess.log > 200s.txt; wc -l 200s.txt`

![image](https://github.com/user-attachments/assets/a8a94df4-860a-4606-bf73-865db4821549)

</details>

Nice again!

the next question is basically the same; this time looking for Status 400:

<details>
  <summary>Click to reveal</summary>

we need to adjust the prior command a bit to ensure we're not looking at time zone information, namely the `-0400` as seen here:

![image](https://github.com/user-attachments/assets/f73701db-1907-421b-8dcb-a57774f62e6f)

in order to avoid this, we can use `awk` instead of `grep`. `grep` alone will include some Status 200s and Status 502s, etc. the status codes exist in the 9th column, so let's try:

`awk '{print $9}' nginxaccess.log| grep "400" > 400s.txt; cat 400s.txt`

![image](https://github.com/user-attachments/assets/b6051dc7-e925-48b7-8577-c4890737f239)

and the total is:

`wc -l 400s.txt`

![image](https://github.com/user-attachments/assets/c742bbd3-80c5-4502-9e8d-3a012516cc36)

unfortunately, because of how `awk` interprets "", we are missing some of the Status 400's. One example being the 5th line of the file:

![image](https://github.com/user-attachments/assets/74e545f5-2e5e-4130-b64e-e7c5c2576afc)

because it has `""`, from `awk`'s point of view, it should return `0` instead of `400`. so let's turn to ChatGPT and see if it can help.

![image](https://github.com/user-attachments/assets/27401406-9593-4efe-891b-1df8a44d7e6e)

this looks like what we need. let's try it.

`awk -F'"' '{split($3, a, " "); if (a[1] == 400) print $0}' nginxaccess.log`

![image](https://github.com/user-attachments/assets/bb1de7a3-c5f6-48e4-9b0b-25412f2998a7)

well, it's not very clean, but upon visual inspection, it did grab the `"" 400`-type lines, so let's drop it in a file and do a line-count on it:

`awk -F'"' '{split($3, a, " "); if (a[1] == 400) print $0}' nginxaccess.log > 400s.txt; wc -l 400s.txt`


![image](https://github.com/user-attachments/assets/451ca5f1-e32b-479c-ab84-0268ce88b61c)

there we go! finally! lol


</details>





<details>
  <summary>Click to reveal</summary>


</details>





<details>
  <summary>Click to reveal</summary>


</details>





<details>
  <summary>Click to reveal</summary>


</details>





<details>
  <summary>Click to reveal</summary>


</details>





<details>
  <summary>Click to reveal</summary>


</details>





<details>
  <summary>Click to reveal</summary>


</details>




