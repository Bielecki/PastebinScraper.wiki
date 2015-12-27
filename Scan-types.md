# Scan types
You can split scan types into two categories - long and short. The long scans are "full" and "long", while short ones are "extended" and "short". 

***

# Long scans 
Long scans are for scanning Pastebin for long time, i.e. several hours and longer. It's because it creates big folders tree:  
`results/scantype/foo/year/month/day/hour-minute-second - foo`  
(like `results/full/debian/2015/12/23/04-15-33 - PasteKey`).  
As you can see, PasteKey is saved in filename, so you can open paste in Pastebin browsing http://pastebin.com/[PasteKey]. You can also fast review list of these files using `tree results/scantype/foo/`.

### Full scan
    ./PastebinScraper -s full foo
Use full scan to have a whole pastes that have a lines matching your query.

### Long scan
    ./PastebinScraper -s long foo
Use long scan to have only a lines from pastes that are matching your keyword. 

***

# Short scans
Short scans however are useful when you don't want to scan Pastebin for a long time, but just a few minutes or few hours, because it creates just one file for keyword that you're looking for, and stores all matching pastes inside, separated by lines. Inside this file are also stored links to pastes, just before each paste content. However, when using short scans you have to remember to turn it off when you are done. Otherwise file with output will get bigger and bigger, as the more pastes over time will be included in this file.

### Extended scan
    ./PastebinScraper -s extended foo
Use extended scan to output whole, multiple pastes, just like in short scan.

### Short scan
    ./PastebinScraper -s short foo
Use short scan to output only the lines that are matching your query.