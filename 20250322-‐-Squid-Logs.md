# Squid Log Forensics

we are given a `squid_access.log` squid proxy log file and are asked the following questions:

1. In what year was this log saved?
1. How many milliseconds did the fastest request take?
1. How many milliseconds did the longest request take?
1. How many different IP addresses did the proxy service in this log?
1. How many GET requests were made?
1. How many POST requests were made?
1. What company created the antivirus used on the host at 192.168.0.224?
1. What url is used to download an antivirus update?

just for my own sanity, and to easily answer some of the date/time related questions, let's convert all the timestamps from Epoch time to regular timestamps:

<details>
  <summary>Click to reveal</summary>

`awk '{ cmd="date -d @"$1" \"+%Y-%m-%d %H:%M:%S\""; cmd | getline date; close(cmd); print date, $0 }' squid_access.log > new.log`

`head new.log`

![image](https://github.com/user-attachments/assets/04f1abd2-45ff-4f32-8ca3-75f9c5bb64e4)

looks pretty good. now we can easily answer Question 1. 

</details>

On to Question 2. in order to answer this one, we need to understand the structure of squid logs. squid logs don't have column headers, but if they did, they would look like this:

<html><body>
<!--StartFragment-->

Timestamp	Response_Time_ms	Client_IP	Result_Code	Size_Bytes	HTTP_Method	URL	User_Ident	Hierarchy_Status	Content_Type

1619654401.123	456	192.168.1.100	TCP_MISS/200	512	GET	http://example.com/index.html	-	HIER_DIRECT/93.184.216.34	text/html

</tbody><!--EndFragment-->
</body>
</html>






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

