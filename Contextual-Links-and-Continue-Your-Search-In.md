We will need to add two kinds of additional links:

1. Continue Your Search In - taking you to other systems if we don't have the item.
2. Contextual Links - taking you to other important things in _our_ library

## Continue Your Search 

Lets you search in other silos. One piece of feedback we've gotten is that people want to use something like this when they see all the copies are checked out and don't want to recall it. It seems like we could break this down into different actual functions based on interface.

### Current Setup

The CAT continue search links to:

- LionSearch
- WorldCat
- EzBorrow
- UBorrow
- Google Scholar
- HathiTrust
- Google Books

It displays on search results pages + item pages. The _point_ of these is to:

a. help people search in the right place if they're searching for the wrong thing (e.g. you want an article, try Google Scholar or Lionsearch) 
b. connect people whose results are poor with ILL services (EZBorrow, UBorrow, Worldcat->Illiad)  
c. help people find other copies of things we don't have (HathiTrust, Google Books)  

Note, this carries the search term from the most recent search, which is helpful on the search page but _not necessarily_ on the item page.

### Function: Request via ILL

Title, something like "Borrow from other libraries" or something? Links to search in:

- WorldCat (which has Illiad connection)
- E-ZBorrow (Pennsylvania libraries)
- UBorrow (Big Ten libraries)



### Tentative Display

Right now, most people seem to only display them when you're on an item page. That doesn't do much for the point unless you have no items available or want to connect people with physical copies of e-resources (unfortunately, we can't just see if an item is only online and add ILL links if so because our print/online records are generally separate).

Can we use these to augment our error messages? Display if people have fewer than X results? No matches? Let's review the actual _point_ and consider the most meaningful way to make use of them.


## Contextual Links

In the first pass, most of these are on the front page, which is probably fine.

We will want to add a link to the Course Reserves which appears on every page. Probably header? It would take you to the _current_ Course Reserves page.