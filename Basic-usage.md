# Usage
    ./PastebinScraper [-hE] [--limit amount] [--lang language] [--repeat seconds] -s scantype keyword
Script should be manually runned in background - i.e. `./PastebinScraper --scan short foo &` or in screen. That's because script is not putting itself into background and will be running in foreground.
Scans are repeating every specified time (default are 60 seconds) until user interruption (`^C`).


# Options
Available options are:

`-h, --help` - display help and exit.  
`-E, --extended-regexp` - enable this flag to use regex in your searches. It changes `grep` into `egrep`. You can use it to search multiple keywords at once. For example, `./PastebinScraper -E -s short "(jpg|png)"` will output every line that has word "jpg" or "png". **Remember to quote your keywords while using this flag.**  
`-s, --scan scantype` - select scantype. See "[Scan types](https://github.com/Bielecki/PastebinScraper/wiki/Scan-types)". **This flag is required**.  
`--limit amount` - limit amount of results at one scan loop. Amount has to be a number in the range from 1 to 500. Default is 50.  
`--lang language` - select language type to be scrapped. If you select language that is not on the list, PastebinScrapper will not start. Language list is available at https://pastebin.com/api#5.  
`--repeat seconds` - loop scan every [amount]. Variable has to be specified in seconds, and it has to be greater than 0. Again, see [Pastebin Api FAQ page](https://pastebin.com/api_scraping_faq).  