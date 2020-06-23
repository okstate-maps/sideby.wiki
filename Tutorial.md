# Tutorial

This page provides a step by step introduction to adding comparison layers and overlays to Sideby.

**1.** To start the application with a blank slate, append `#builder` to the url.

   [https://okstate-maps.github.io/sideby/#builder](https://okstate-maps.github.io/sideby/#builder)

**2.** Add your first layer by pressing the Add Comparison Layer button at the bottom of the screen.

   <p align="center">
     <img height=300 alt='Sideby builder screen' src='https://github.com/okstate-maps/sideby/raw/master/doc/tut1.jpg'/>
   </p>

**3.** You'll now see a dialog box with a form to fill out (hooray).

   <p align="center">
     <img height=550 alt='Add Comparison Layer dialog' src='https://github.com/okstate-maps/sideby/raw/master/doc/tut2.jpg'/>
   </p>
   
**4.** Let's add our first layer. Let's add a basemap from Esri. Visit this ArcGIS.com [item page](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9). Scroll to the bottom of the page and locate the URL section. Click the copy button.

   <p align="center">
     <img alt='Copy ArcGIS service URL' src='https://github.com/okstate-maps/sideby/raw/master/doc/tut3.jpg'/>
   </p>
   
**5.** Paste the URL into the URL box. Notice that the **Type of Layer** field automatically selects Esri Tiled Map Layer. Many layer types will auto populate based on the URL, but not every one.

   <p align="center">
     <img alt='Paste URL into URL field' src='https://github.com/okstate-maps/sideby/raw/master/doc/tut4.jpg'/>
   </p>

**6.** Next, fill out the display name field. This is the text that will be shown on the layer's selection tile as well as in the top right corner of the map. Keep it as short as possible. Twenty characters or less is ideal. Anything longer than that will be truncated, although a tooltip with the full display name will be shown when a user hovers over the tile. For this example, enter in World Imagery.

  <p align="center">
     <img alt='Enter a display name' src='https://github.com/okstate-maps/sideby/raw/master/doc/tut5.jpg'/>
   </p>

**7.** *(Optional)* This step is pointing to a image to use as the background of the layer tile. While optional, it is highly recommended. 
