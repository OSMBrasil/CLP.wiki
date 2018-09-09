Welcome to the CLP wiki!

## Teste de carga de cidades

1. Git clone no servidor.. Por exemplo em /opt: `cd /opt/gits; git clone https://github.com/datasets-br/city-codes.git`

2. Conferir se psql adequado e entrar: `psql --version`= 10, por exemplo, `psql  postgres://postgres:postgre@localhost:5432/osm_tests`
 
3. `CREATE EXTENSION postgis; SELECT PostGIS_version();` = 2.2 ou maior

4. script de instalação abaixo.


```sql 
CREATE TABLE g(id serial, geom geometry);
 
CREATE FUNCTION readfile(p_file text, p_content text) RETURNS text AS $$
  o=open(args[0],"r")
  o.write(args[1])
  o.close()
  return "ok"
$$ LANGUAGE PLpythonU;

INSERT INTO g(id,geom) VALUES (5,ST_AsText(ST_GeomFromGeoJSON( 
   readfile('/opt/gits/city-codes/data/dump_osm/SP/SaoPaulo.geojson')
)));
----

with sampa as (
  select st_setSRID(geom,4326) geom_wsg84 , ST_SetSRID(geom,4674) geom_sirgas 
  from g where id=5
) 
  SELECT wsg_area, wsg_area=sir_area eq_area, wsg_per, wsg_per=sir_per eq_per,
         st_equals( ST_CollectionExtract(geom_wsg84,3) , ST_CollectionExtract(ST_Transform(geom_sirgas,4326),3) )
  FROM (
    select *,st_area(geom_wsg84) as wsg_area, st_area(geom_sirgas) sir_area,
           st_perimeter(geom_wsg84) as wsg_per, st_perimeter(geom_sirgas) sir_per
    from sampa
  ) t;
-- deveria dar área de ~1,5km2 chiii
```



