# Introduction to robots.txt validation
Robots.txt informs if a crawler can access and extract information or not. To check this information there is to add “/robots.txt” to the end of the platform url like: https://citizenscience.dk/robots.txt

* Check, for instance robots.txt file for https://citizenscience.dk/robots.txt webpage

The restrictions are:

* Blocking all the content
* Blocking web crawler access to some content or some crawler type
* Allowing web crawler access to all content

The structure of the document is a list of crawlers and the blocking information. For each one, there is specified:

* User agent: type of crawler that will be blocked
* Allow or Disallow: For each crawler, the content to be blocked or allowed.

It is important to check if the crawler executed is allowed (some restrictions are for google crawler only). The information “User-agent: *” means all the crawlers.

The wp2 list of platforms document contains a column (V) where you can check if the platform can be crawled.  The possibilities are:

* Green color: the platforms can be crawled.
> * Restriction means that there are other restrictions but not for the content we want to crawl.
* * Ok means that there is no restrictions for any crawler
* Yellow color: pending to define.
* * Don’t know means that there is no information or there is no robots.txt file.

## Blocking all the content
All the crawlers are blocked. None can extract content. The file will contains:

* User-agent: * 
* Disallow: /

## Blocking web crawler access to some content
It is important to check if the page where we want to extract the information is allowed like so, the type of crawler. 

For Spanish citizen science platform it is not allowed for all the crawlers (*) “/wp-admin/“ content but, it is allowed “/wp-dmin/admin-ajax.php”. As content “/proyecto-cc/” is allowed, then we can execute the crawler.

* For instance, robots.txt file for https://ciencia-ciudadana.es/ webpage

For Österreich forscht platform it is not allowed for all the crawlers (*) “/administrator/“, “/bin/“,  “/cache/“, etc… content. As content “/projekte/” is allowed, then we can execute the crawler.

* For intance, robots.txt file for [https://www.citizen-science.at/ ](https://www.citizen-science.at/)webpage

For University of Dundee platform it is not allowed for all the crawlers (*) “/virtualhosts/“, “/media/“,  “/xml/“, etc… content but for specific crawlers “funnelback”, “SiteCheck-sitecrawl by Siteimprove.com” or “LinkCheck by Siteimprove.com” all the content is blocked. As content “/leverhulme/citizenscience/” is allowed, then we can execute the crawler.

* For instance, robots.txt file for https://www.dundee.ac.uk/ webpage

## Allowing web crawler access to all content
All crawlers can access all the content. The “Disallow” field should show no content.

* For instance, robots.txt file for https://www.open-sciences-participatives.org/ webpage

## Issues/Comments 
* [Natural history museum of london website](https://www.nhm.ac.uk/take-part/citizen-science.html) contains the restriction “Disallow: /*.pdf”. All the “.pdf” files are stored in the “Resources” descriptor.
* [Citizen science center Zurich website](https://lab.citizenscience.ch/en/discover) and IRIS association website, add the string “?robots=1” to the URL when writing “robots.txt”. 
* The following list of websites does not have robots.txt or don’t open it. 
* * [Idereen Wetenschapper](https://www.iedereenwetenschapper.be/)
* * [EU citizen science platform](https://eu-citizen.science/)
* * [Citizen Science Germany](http://www.citizen-science-germany.de/)
* * [Ireland Environmental protection agency](http://www.epa.ie/)
* * [ZAMG](https://medborgarforskning.se/lankar/)
* * [Scotland's environment](https://www.environment.gov.scot/)
* * [Zooniverse](https://www.zooniverse.org/)
* * [Instant wild](https://instantwild.zsl.org/)
* * [Environment Live’s Citizen Science portal](https://environmentlive.unep.org/)