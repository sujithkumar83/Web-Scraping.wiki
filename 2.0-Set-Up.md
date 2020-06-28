# Install using Anaconda
* Create a new Environment in _Environments_
* Select Python 3.7 for the environment
* go to scrapy.org
* copy the conda installation line
* on the new env created click play and go to command line. Type the following
`C:\Users\sujithk>conda install -c conda-forge scrapy==1.6 pylint autopep8 -y`
* After finishing install check installation status by typing _scrapy_ in commad line and enter. It should print out Scrapy version and options.

# Scrapy Options
* Batch: Type in _Scrapy batch_ in console. This basically kicks off a benchmarking test on your pc to understand the performance. 

![Fig 1: Scrapy Batch command stats](https://github.com/sujithkumar83/Web-Scraping/blob/master/imgs/Scrapy%20batch.png)

* Fetch: This will fetch the HTML markup for the website you specify. Typing in _scrapy fetch https://www.google.com/_ gets you google.com's raw html

![Fig 2: Scrapy Fetch (fetch raw HTML from target website](https://github.com/sujithkumar83/Web-Scraping/blob/master/imgs/Scrapy%20fetch.png)

* Rest of the commands

![Fig 3: Rest of Scrapy commands](https://github.com/sujithkumar83/Web-Scraping/blob/master/imgs/Scrapy%20other%20commands.png)

