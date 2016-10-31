10/21/2016 Natasha

*After Allie Kanik converted the address column in gunmap_data_20160929.csv into latitude/longitude coordinates using Google Refine, there were several rows leftover that the software could not convert. I hand coded these rows using latlong.net. Additionally, reporter Jeff Benzing obtained about 110 new  incidents from the city, so I added these rows to the dataset and handcoded the lat/long. I created combined_latitude and combined_longitude columns to marry the bing_latitude and bing_longitude columns with the handcoded lat/long incidents.

*After doing this, I created a new file titled 20161021_complete_gunmapdata.xlsx which contained all of the data we need for the map. There were 32 incidents that we could not identify the location for because the address column only listed a street name and no cross street or direct address. We did not include these in our dataset. These incidents are preserved in a Google Spreadsheet (http://bit.ly/2dufyvE) and in gunmap>data>allrows_complete_gunmap_20161021.xlsx.

*I turned 20161021_complete_gunmapdata.xlsx into 20161021_complete_gunmapdata.csv and then used csvkit to convert the combined_latitude and combined_longitude columns to geojson. I then created a folder in our root folder called geojson and saved the file as 20161019_complete_gunmapdata.geojson. The map also requires an identical javascript file with the geojson and an assigned variable, so i created 20161019_complete_gunmapdata.js with that code.

10/31/2016

Removed this point from map because couldn't geocode correctly:

        {
            "type": "Feature", 
            "geometry": {
                "type": "Point", 
                "coordinates": [
                    -80.82135773, 
                    37.75056839
                ]
            }, 
            "properties": {
                "VICTIM_ID": "", 
                "TYPE": "Non-fatal Shooting", 
                "CCR": "16096892", 
                "DATE": "5/26/16", 
                "TIME": "", 
                "HOUR": "18", 
                "LOCATION": "Ramp From Reedsdale St to Rt.65/Ridge Av &", 
                "CENSUS_TRACT": "", 
                "NEIGHBORHOOD": "Chateau", 
                "ZONE": "1", 
                "WEAPON": "", 
                "weapon_type": "Firearm", 
                "MOTIVE": "", 
                "VICTIM_RACE": "", 
                "VICTIM_SEX": "", 
                "VICTIM_AGE": "", 
                "ACTOR_CT.": ""
            }
        },

Removed 10/31/16 because it didnt' have a cross street:

        {
            "type": "Feature", 
            "geometry": {
                "type": "Point", 
                "coordinates": [
                    -79.866275, 
                    40.415946
                ]
            }, 
            "properties": {
                "VICTIM_ID": "", 
                "TYPE": "Non-fatal Shooting", 
                "CCR": "11154392", 
                "DATE": "8/14/11", 
                "TIME": "", 
                "HOUR": "2", 
                "LOCATION": "Jefferson ST &", 
                "CENSUS_TRACT": "", 
                "NEIGHBORHOOD": "Central North Side", 
                "ZONE": "1", 
                "WEAPON": "", 
                "weapon_type": "Firearm", 
                "MOTIVE": "", 
                "VICTIM_RACE": "", 
                "VICTIM_SEX": "", 
                "VICTIM_AGE": "", 
                "ACTOR_CT.": ""
            }
        },