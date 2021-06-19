
This is short documentation demonstrating API use. There are two ways to use this API. As I like to call it, modes. But by all means, please don't use the API for any bad purposes. Also, this is a hobby project, and will most likely not fit your needs. I will continue to maintain it when needed but don't expect full maintenance every time an issue arises. 

## Module Mode
Module Mode is for python users only. If you are writing your program in python, copy the contents of 'anime_scraper.py' into your directory. I don't have it on PyPI yet, and will likely post it soon, but for now please use this method.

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


 


