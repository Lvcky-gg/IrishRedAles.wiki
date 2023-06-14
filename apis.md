# Geocode

## I used the React Geocode API from Google in order to change lat/lng data to addresses.
- This was used to conditionally check the form data when an address is passed in. If it is not valid, the api will not pass a lat/lng and create an error.
```
const handleEditorSubmit = async (e, { details }) => {
    e.preventDefault();

    if (latitude === "" || longitude === "") {
      setErrors(["Invalid address"]);
    } else {
      setErrors([]);
      dispatch(clearBrewErrors());
      const newBrew = await dispatch(
        updateBreweries({
          breweryName: name,
          description: details,
          addressLineOne: addressLineOne,
          city: upperCaseCity(city),
          state: filterState(state.trim()),
          country,
          lat: +latitude,
          lng: +longitude,
          zip: zip,
          breweryId: +breweryId,
        })
      );

      if (updateBreweries.rejected.match(newBrew)) {
      } else {
        setErrors([]);
        dispatch(clearBrewErrors());
        setName("");
        setAddressLineOne("");
        setCity("");
        setState("");
        setZip("");
        setCountry("");
        setLatitude("");
        setLongitude("");
        navigate(`/breweries/${breweryId}`);
      }
    }
  };
```
- It was also used to grab data from the dom to find local cities that the user is in.
```
 if (navigator.geolocation) {
    (async () => {
      await navigator.geolocation.getCurrentPosition(showPosition, (e) => e, {
        maximumAge: 60000,
        timeout: 5000,
      });
      await Geocode.fromLatLng(lat, lng).then(
        (res) => {
          setState(res.results[0].address_components[5].short_name);
          setCity(res.results[0].address_components[3].long_name);
        },
        (error) => {}
      );
    })();
  }
```
## I used the Google Maps API to create a custom map
- I used a basic styled map in order to achieve this.
```
    <div className="map_page__container">
      <div className="GoogleMap">
        {isLoaded && (
          <GoogleMap
            mapContainerStyle={containerStyle}
            zoom={12}
            center={currentPosition}
            onUnmount={onUnmount}
            backgroundColor="rgba(253, 253, 253, 0.25)"
            options={{ styles: mapStyle }}
          >
            {breweries &&
              breweries
                .filter((brewery, idx) => idx < 6)
                .map(({ id, breweryName, lat, lng }) => (
                  <Marker
                    key={id}
                    position={{ lat: +lat, lng: +lng }}
                    title={breweryName}
                    id={id}
                    onClick={() => navigate(`/breweries/${id}`)}
                    streetView={false}
                  />
                ))}
          </GoogleMap>
        )}
      </div>
    </div>
```
- I used AWS S3 to handle photo upload
```
router.post(
  "/:breweryId",
  singleMulterUpload("image"),
  // singlePublicFileUpload("image"),
  requireAuth,
  async (req, res) => {
    const { breweryId } = req.params;
    const userId = req.user.id;
    const imgUpload = await singlePublicFileUpload(req.file);
    const img = await Photo.create({
      breweryId: +breweryId,
      userId: +userId,
      URL: imgUpload,
    });
    res.status(200);
    res.json(img);
  }
);
```

