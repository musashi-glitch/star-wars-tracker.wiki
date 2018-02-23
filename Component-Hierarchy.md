# React Component Hierarchy with Wireframes

### 
 

## Functional Component Hierarchy
###
- `Root`
  - `App`
    - `Nav`
    - `Home`

## Nav
###
- Nav
  - Components
    - `StoryIcon`
    - `NavFavoriteBtn`
      - State: `totalFavorites`

**Note:** All other components are rendered inside of main page.

## Home
###
- Home
  - Components:
    - `OptionsContainer` + `Option`
      - Route: `/`

![Home](https://s3.us-east-2.amazonaws.com/fcc-weather-app/star-wars-tracker/Capture2222.JPG)

## Results
###
- ResultsContainer
  - Routes:
    - `/people`
    - `/places`
    - `/vehicles`
  - Components
    - `ResultsContainer`      
      - State:
        - People: `Name`, `Homeworld`, `Species`, `Language`, `Homeworld Population`
        - Planets: `Name`, `Terrain`, `Population`, `Climate`, `Residents`
        - Vehicles: `Name`, `Model`, `Class`, `Number of Passengers`

![ResultsContainer](https://s3.us-east-2.amazonaws.com/fcc-weather-app/star-wars-tracker/Capture2.JPG)

- ResultsCard
  - Components
    - `ResultCard` + `ResultData` + `ResultHeading` + `ResultFavoriteBtn`      
      - State: `favorited`

![ResultsContainer](https://s3.us-east-2.amazonaws.com/fcc-weather-app/star-wars-tracker/helloJPG.JPG)
