First, service GetTile should be checked to make sure the service is up and running (it should!). Feed your browser with this URL:


    vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer/WMTS/?
	Service=WMTS&Request=GetTile&Version=1.0.0&
	layer=Basisdata_Intern_NP_Antarktis_WMTS_3031&
	style=default&
	Format=image/jpgpng&
	tilematrixset=default028mm&
	TileMatrix=0&
	TileCol=4&
	TileRow=4
      

If you see a map tile now you have the right address. If not, something is wrong with your address or service is not up (complain to NPI)..

Walk through:

       var EPSG = 'EPSG:32761'; // Antarctic - WGS 84 / UPS South 
       proj4.defs(EPSG, "+proj=stere +lat_0=-90 +lat_ts=-90 +lon_0=0 +k=0.994 +x_0=2000000 +y_0=2000000 +ellps=WGS84+datum=WGS84 +units=m +no_defs");
       var projection = ol.proj.get(EPSG);

You can find the **projection** at the correct spatial reference pages f.ex. http://spatialreference.org/ref/epsg/wgs-84-ups-south/ under "Proj4js format"


         var origin = [-28567900,32567900];

You need to find the center coord (**origin**) for your map , I found mine under http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer, search for "Origin" - here X: -2.85679E7
Y: 3.25679E7. If origin is not available, it can be found alternatively by generating it from the projection extent.

         var resolutions = [21674.7100160867,10837.35500804335,5418.677504021675,2709.3387520108377,1354.6693760054188,677.3346880027094,338.6673440013547,169.33367200067735,84.66683600033868,42.33341800016934];
         var matrixIds = [0,1,2,3,4,5,6,7,8,9]

Resolutions can be found under "Tile info", see http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer where all levels are described with resolutions and level id (10 levels = matrixIds array). Resolutions array starts with level 0.

Then set up the WTMS service:

       var url = "http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer/WMTS";

       var layer = new ol.layer.Tile({
          source: new ol.source.WMTS({
            attributions: '© Norwegian Polar Institute',
            url: url,
            layer: 'Basisdata_Intern_NP_Antarktis_WMTS_3031',
            matrixSet: 'default028mm',
            format: 'image%2Fjpgpng',
            projection: projection,
            tileGrid: new ol.tilegrid.WMTS({
               origin: origin,
               resolutions: resolutions,
               matrixIds: matrixIds
           }),
           style: 'default'
        })
      });

_url_ link can be found under service information http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer, "WTMS" upper left corner, the getCapabiblities.

**layer** can be found under the WTMS getCapabilities pages, "Layer - ows:Identifier".

**matrixSet** look for "TileMatrixSetLink-TileMatrixSet".

**format** Back to http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer page, look for format, here it is MIXED which translates to image/jpgpng (or image%2Fjpgpng used in the HTTP GET request).

**style**  Can be set to _default_

Finally, set up display:

    var map = new ol.Map({
       layers:[layer],
       target: 'map',
       controls: ol.control.defaults({
       attributionOptions: {
          collapsible: false
       }
       }),
       view: new ol.View({
          projection: projection,
          center: ol.proj.transform([0, -90], 'EPSG:4326', EPSG),
          zoom: 4
      })
      });

You want the view as in your projection, thus include projection and you need to transform your map center coord from EPSG:4326 (standard view mode in OpenLayers) to your wanted projection. Also remember to switch lat and long since OpenLayers read coord in the opposite way...**Zoom** to the appropriate start level.


**Full code:**

        var EPSG = 'EPSG:32761'; // Antarctic - WGS 84 / UPS South 

        proj4.defs(EPSG, "+proj=stere +lat_0=-90 +lat_ts=-90 +lon_0=0 +k=0.994 +x_0=2000000 +y_0=2000000 +ellps=WGS84 +datum=WGS84 +units=m +no_defs");

       var projection = ol.proj.get(EPSG);
 

       var origin = [-28567900,32567900];
       var resolutions = [21674.7100160867,10837.35500804335,5418.677504021675,2709.3387520108377,1354.6693760054188,677.3346880027094,338.6673440013547,169.33367200067735,84.66683600033868,42.33341800016934];
       var matrixIds = [0,1,2,3,4,5,6,7,8,9]
   

       var url = "http://vilhelm.npolar.no/arcgis/rest/services/Basisdata_Intern/NP_Antarktis_WMTS_3031/MapServer/WMTS";

       var layer = new ol.layer.Tile({
           source: new ol.source.WMTS({
           attributions: '© Norwegian Polar Institute',
           url: url,
           layer: 'Basisdata_Intern_NP_Antarktis_WMTS_3031',
           matrixSet: 'default028mm',
           format: 'image%2Fjpg',
           projection: projection,
           tileGrid: new ol.tilegrid.WMTS({
                origin: origin,
                resolutions: resolutions,
                matrixIds: matrixIds
          }),
          style: 'default'
      })
     });

     var map = new ol.Map({
       layers:[layer],
       target: 'map',
       controls: ol.control.defaults({
       attributionOptions: {
         collapsible: false
      }
    }),
       view: new ol.View({
          projection: projection,
          center: ol.proj.transform([0, -90], 'EPSG:4326', EPSG),
          zoom: 4
       })
    });


