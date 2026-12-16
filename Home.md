Welcome to the i70-weather wiki!

Next Updates:
Replace the placeholder in getForecast() with logic that builds real LocationWeather results.

Choose the locations to show along I-70, with each location’s name and coordinates. Start with a handful of towns or checkpoints.
Adjust Forecast.windSpeed to a String. NWS returns wind speed as text such as "5 to 10 mph", not always as a number.
Implement getForecast(hours) to loop through your locations:
Call nwsClient.getPoint(...).
Get properties.forecastHourly from its JSON.
Fetch that URL with nwsClient.getHourlyForecast(...).
Read properties.periods, map the relevant fields into Forecast objects, and keep periods within the requested time window.
Create a LocationWeather for each place and return them in new Places(locationWeathers).
That will make the controller endpoint return actual forecasts instead of the empty list it currently returns. Then test it with a request like GET /api/i70/forecast?hours=72.

One important detail while implementing: the forecast period timestamps include time-zone offsets, so parse them as OffsetDateTime, which your Forecast.java already uses.
