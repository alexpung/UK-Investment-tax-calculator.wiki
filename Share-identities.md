The application manage share identities using ticker name and ISIN.

By default all tickers with different names are separate entities.
1. If a ticker imported have an exchange suffix (e.g. DISm) they are removed automatically and shown as "DIS".
1. If two different ticker names imported have the same ISIN they are treated as the same identity and matched and pooled in same S104 pool.
1. If two ticker names are the same and have different ISIN they are treated as the different identities, this happens as ticker names are recycled.

1. If there is a NewCo operation ticker names and ISIN would be different. To treat them as the same share identity you need to manually go to corporate action page and select "Share identities" drop down and input the old and new tickers.