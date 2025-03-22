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






awk '{ cmd="date -d @"$1" \"+%Y-%m-%d %H:%M:%S\""; cmd | getline date; close(cmd); print date, $0 }' access.log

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

