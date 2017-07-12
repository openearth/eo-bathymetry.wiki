Welcome to the eo-bathymetry wiki!

[Geostience Australia Paper on intertidal bathymetry](https://www.researchgate.net/profile/Stephen_Sagar3/publication/316462778_Extracting_the_intertidal_extent_and_topography_of_the_Australian_coastline_from_a_28_year_time_series_of_Landsat_observations/links/590937f00f7e9b1d0814720d/Extracting-the-intertidal-extent-and-topography-of-the-Australian-coastline-from-a-28-year-time-series-of-Landsat-observations.pdf)


### Roadmap
* extract time monitoring stations times series (in-situ)
* given a polygon (maybe satellite image bounds or a processing box), find intersecting model cells and extract water levels for these cells at given times (extracted from image start_time)
> (time, model_domain_id, cell_id, value)
* convert all model grids to shapefiles, to import to EE
* select boxes to perform processing
* implement prototype algorithm to generate (partial) water masks from satellite date
* horizontal bias removal



