With the high-resolution images taken by Landsat and accessible through Google Earth Pro, the spatial analysis was accomplished by **ERDAS IMAGINE** and **Arc GIS**. We yielded classified raster images, heatmaps of informal structures, and percentage of informal/formal building footprints to the Khayelitsha district. 

# **Classify Aerial Image with ERDAS IMAGINE**

With high-resolution images of Khayelitsha from 2015-2018 (images taken on Jan./Feb. were selected), we ran a supervised classification with [**ERDAS IMAGINE**](https://www.hexagongeospatial.com/products/power-portfolio/erdas-imagine). All the aerial images were classified into five categories: 

| Category      | Criteria                                    |
| ------------- |:-------------------------------------------:|
| No data       | Moise and no data cells                     | 
| Formal        | Building footprints of formal settlements   |  
| Informal      | Budiling footprints of informal settlements | 
| Green         | Areas with plantings                        |
| Bare          | Bare land                                   |
| Road          | High ways, main roads, and other minor roads|

According to the classification criteria, 40-100 training points were manually selected to build a signature file which provided information regarding the color, texture of each category through machine learning. The classification process compared the image with the signature file and built a raster accordingly. 
 
# Creating Heat Map and Calculating the Percentage of informal/formal Building Footprints with ArcGIS

The classed raster image was processed with geoprocessing tools in ArcGIS. The following model was used: 
![Geoprocessing Model](https://drive.google.com/file/d/1Jg7x0Uj0UpttLjbQlU-7zDeZ2792Zy-v/view?usp=sharing)



