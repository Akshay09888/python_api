# python_api
This Python program uses an API to fetch and display a random quote with proper error handling.
📌 What does your script do?

This script gets a random quote from the internet and shows it on the screen.
It prints the quote text, author name, and length of the quote.

⸻

🌐 Which API did you use?

I used the Quotable API.
This API provides random quotes along with author information.

⸻

⚠ What broke while building it?

At first, the program failed because the internet connection was not available.
I fixed this by adding error handling using try–except blocks.

⸻

▶ Show it running

When the program is run, it shows output like this:

Quote: Believe you can and you're halfway there.
Author: Theodore Roosevelt
Length: 44


I forgot to install the requests library at first.
The program gave an error.

Fixed it by : pip install requests 

But it failed again so instead I used   : python -m pip install requests
