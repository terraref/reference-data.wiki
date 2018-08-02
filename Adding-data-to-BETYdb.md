# Beginning of season metadata

## Add Experiment
## Add Treatment
## Add plots (sites)
## Add citation - sites relationships

example: https://github.com/terraref/reference-data/issues/192#issuecomment-343641802

```sql
INSERT INTO citations_sites (citation_id, site_id) 
   SELECT c.id, s.id 
   FROM (select id from citations where author = 'Andrade, Pedro') 
     AS c CROSS JOIN (select id from sites where sitename like 'MAC Field Scanner%'
    and id not in (select distinct site_id from citations_sites where 
          citation_id not in (select id from citations where author = 'Andrade, Pedro'))
) AS s;

```

# For a new extractor

## Add variables

use existing or create new one
follow standard naming if possible

## Add methods