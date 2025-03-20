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





<details>
  <summary>Click to reveal</summary>


</details>




