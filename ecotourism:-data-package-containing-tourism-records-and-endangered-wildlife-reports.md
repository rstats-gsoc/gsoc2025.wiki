## Background

This project will provide a data package that can be used for teaching. It can be used to teach visualisation of data with maps, temporal data and making basic plots.

## Related work

An example package is [nycflights13](https://nycflights13.tidyverse.org) that contains multiple linked tables. It is motivation to make a similar data set on tourism records related to wildlife sightings available. 

## Details of your coding project

The project involves

- pulling records from three different databases, subsetting and organising
- spatially and temporally match records to provide tables
- document code for creating and updating the data
- write a vignette with example usage
- prepare the package for CRAN submission

## Expected impact

Data packages have made substantial impact on the community. They are used in classrooms for teaching, and for examples in published research. A great example is the [palmerpenguins](https://allisonhorst.github.io/palmerpenguins/articles/intro.html).

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Di Cook <dicook@monash.edu> is the
  author of numerous R packages including tourr, nullabor, GGally.
- Other Dev <other.dev@gmail.com> is an expert in machine learning,
  and has previous GSOC experience with
  NAME_OF_OPEN_SOURCE_ORGANIZATION in 2015-2016.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

MENTORS: write several tests that potential contributors can do to
demonstrate their capabilities for this particular project.  Ask some
hard questions that will give you insight about how the contributors write
code to solve problems. You'll see that the harder the questions that
you ask, the easier it will be for you to choose between the contributors
that apply for your project!  Please modify the suggestions below to
make them specific for your project.

- Easy: Download the occurrence data of platypus in Australia from the Atlas of Living Australia, and make a map showing the spatial locations of sightings for 2024.
- Medium: Use the [GSODR](https://github.com/ropensci/GSODR) to download one year of daily weather data including temperature and precipitation for a station in Victoria, Australia near where large numbers of platypus are spotted.
- Hard: Taking the names of tourism locations described in this variable `Stopover state/region/SA2` from the [data-raw/domestic_trips_2023-10-08.csv](https://raw.githubusercontent.com/numbats/ecotourism/refs/heads/main/data-raw/domestic_trips_2023-10-08.csv) write code to geocode the locations with latitude and longitude.

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.
