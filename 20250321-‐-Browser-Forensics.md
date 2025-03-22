# Firefox Browser Forensics

given a `browser.sqlite` file, answer the following questions:

1. What did the user search for on craigslist? 
2. What was the current price of bitcoin when the user was browsing? 
3. What Bitcoin exchange did the user log in to? 
4. What is the email that was used to log into the exchange? 
5. What was the ID of the Bitcoin transaction that the user looked at? 
6. What was the total BTC of all the inputs of the Bitcoin transaction?
7. Which bitcoin address received the majority of the Bitcoin in the transaction?


before getting too deep into `sqlite3`, lets see if we can `strings | grep` and answer some of these questions. First, let's try:

<details>
  <summary>Click to reveal</summary>

`strings browser.sqlite|grep 'craigslist'`

![image](https://github.com/user-attachments/assets/57cc59b2-fd93-44fc-89bb-4b80013a6288)

with a keen eye, we see the `&query=bitcoin` part of the URL in the 2nd line and in the 6th from the bottom. to confirm, let's redo our grep statement:

`strings browser.sqlite|grep 'craigslist|grep 'query'  `

![image](https://github.com/user-attachments/assets/0d2a4ec1-dc9d-46e1-930d-6255cb7f2290)

looks good.

</details>

for the second question, let's continue our grepping skills, this time using a `strings|grep|grep` combo again.

<details>
  <summary>Click to reveal</summary>

`strings browser.sqlite|grep 'bitcoin'|grep '\$'` --being sure to escape the `$` with a `\`.

![image](https://github.com/user-attachments/assets/c44bab66-e37e-46b4-b9a3-45eb8fe5de64)

there we go!

</details>

For the 3rd question, let's just look at all the `https` entries and see what we can see:

<details>
  <summary>Click to reveal</summary>

`strings browser.sqlite|grep 'https'`

![image](https://github.com/user-attachments/assets/dc91486d-2ca4-4b07-8b0d-6f50a79c03c9)

Coinbase is a fairly large crypto-exchange, and we can tell by the `.com/accounts/528cf016....` web address that the user logged in and viewed his/her wallet.

</details>

we're doing great so far, and haven't even needed `sqlite3` just yet. amazing!

looking further through our current results, we see some hits for `mail.google.com`, so let's grep for `gmail.com` and see what we get:

<details>
  <summary>Click to reveal</summary>

`strings browser.sqlite|grep 'https'|grep 'gmail'`

![image](https://github.com/user-attachments/assets/316f532e-185f-4297-853a-4ad9cf26c645)


</details>

ok looks good.

keeping this trend going, let's answer the next question by `grep 'transaction'`:

<details>
  <summary>Click to reveal</summary>

`strings browser.sqlite|grep 'transactions'`

![image](https://github.com/user-attachments/assets/3b2e49f1-628c-475b-b7b2-65ef55b07e20)


</details>

Nice.

for the next question, let's finally utilize `sqlite3` and start poking around some tables.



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




