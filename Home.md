
This is short documentation demonstrating API use. There are two ways to use this API. As I like to call it, modes. But by all means, please don't use the API for any bad purposes. Also, this is a hobby project, and will most likely not fit your needs. I will continue to maintain it when needed but don't expect full maintenance every time an issue arises. 

## Module Mode
Module Mode is for python users only. If you are writing your program in python, copy the contents of 'anime_scraper.py' into your directory. Also run `pip install -r requirements.txt` to install dependencies. I don't have it on PyPI yet, and will likely post it soon, but for now please use this method.

Now you can access it as a module.

### Usage
A short example demonstrating module use.
```python
from anime_scraper import *

if __name__ == "__main__":
    # Init scraper
    scraper = AnimeScraper()

    # Call search method
    search_results = scraper.get_search_results("Naruto")

    # Print out results in a nicely formatted string
    print("Search Results:\n---------------------------------")
    for result in search_results:
        print(result)

```
As it's commented this should be fairly obvious but I'll explain anyway.
* `scraper = AnimeScraper()`. In this line, I am initializing the scraper. You have to initialize the scraper, or otherwise, and of course, this should be obvious, you can't call any methods from the API class.

* `search_results = scraper.get_search_results("Naruto")` In this line, I demonstrate calling an API method. get_search_results takes two parameters, the first required, the second optional. The first parameter is the name of the anime to search for. This is of course required. The second parameter is mainly used internally within the API, which name is 'unformatted'. What it will do is give you the raw HTML line which has the title in it, instead of extracting the title from it. This parameter isn't very useful on its own.

* `print("Search Results:\n---------------------------------")...` The next few lines are just formatting the list of results and listing each on its own, which should be obvious.

That was a short example. For more documentation on Module Mode check out the module mode page in the wiki.

## RESTful Mode
This is using the RESTful API to scrape gogoanime. This is to be used in programming languages that are not python, as every programming language can interact with REST APIs.

However, as I am best at python, I will be writing the REST API example in python. It should be similar to other programming languages.
The only dependency required to run this example is the requests library for python, but it will be different for other programming languages. You'll have to research how to interact with RESTful APIs with your specific programming language on your own. Feel free to ask a question in the issues tab!

### Usage
```python
import requests

# Get response
response = requests.post("https://gogo-scraper.herokuapp.com/search", data={"animeName": "Naruto"}).json()

# Format response
for result in response['results']:
    print(result)

```

For more documentation visit the RESTful mode page.





 


