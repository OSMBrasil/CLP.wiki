## Teste de carga de cidades

1. Git clone no servidor.. Por exemplo em /opt: `cd /opt/gits; git clone https://github.com/datasets-br/city-codes.git`

2. Conferir se psql adequado e entrar: `psql --version`= 10, por exemplo, `psql  postgres://postgres:postgre@localhost:5432/osm_tests`
 
3. `CREATE EXTENSION postgis; SELECT PostGIS_version();` = 2.2 ou maior

4. script de instalação abaixo.


```sql 
CREATE TABLE cidade(id serial, nome text, geom geometry);
 
CREATE FUNCTION readfile(p_file text, p_content text) RETURNS text AS $$
  o=open(args[0],"r")
  o.write(args[1])
  o.close()
  return "ok"
$$ LANGUAGE PLpythonU;

INSERT INTO cidade(id,nome,geom) VALUES (1,'SP/SaoPaulo',ST_AsText(ST_GeomFromGeoJSON( 
   readfile('/opt/gits/city-codes/data/dump_osm/SP/SaoPaulo.geojson')
)));
INSERT INTO cidade(id,nome,geom) VALUES (2,'RS/PortoAlegre',ST_AsText(ST_GeomFromGeoJSON( 
   readfile('/opt/gits/city-codes/data/dump_osm/RS/PortoAlegre.geojson')
)));

SELECT id, nome, round(st_area(geom,true)::numeric/(1000.0^2),1) area FROM cidade;

SELECT id, nome, st_area(geom,true) area, 
 st_area(  ST_Transform(ST_SetSRID(geom,4674),4326),  true)
FROM cidade;

```
Resultados:

 id |      nome      |     st_area      
----|----------------|------------------
  1 | SP/SaoPaulo    | 1523.7
  2 | RS/PortoAlegre |  492.5

SaoPaulo deveria dar área de ~1521 km², POA ~496 km² ... tá dentro pois JSON foi simplificado.

Comparando a conversão forçada para SIRGAS (supondo WSG84=SIRGAS) depois de volta para WSG84:

 id |      nome      |       area       |     st_area      
----|----------------|------------------|------------------
  1 | SP/SaoPaulo    | 1523671995.99569 | 1523671995.99584
  2 | RS/PortoAlegre | 492507031.435683 | 492507031.435801

estragou. O estrago foi aplicado duas vezes, está exagerado.. Cabe agora elaborar um protocolo para calcular o erro.

