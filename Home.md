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
* 


