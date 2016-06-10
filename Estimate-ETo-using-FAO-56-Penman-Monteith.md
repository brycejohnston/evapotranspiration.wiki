This example will get the current day's ETo / PET using the FAO-56 Penman-Monteith equation for Manhattan, KS, USA. In this scenario the only weather data we have is max/min air temperature, average relative humidity, and average wind speed. Solar radiation is estimated through provided methods in the FAO module.

```ruby
require 'evapotranspiration'

### Set Location and Date Variables

latitude_deg = 39.183608
latitude_rad = Evapotranspiration::Conversion.deg_to_rad(latitude_deg)

longitude_deg = -96.571669
longitude_rad = Evapotranspiration::Conversion.deg_to_rad(longitude_deg)

altitude = 310.9 # in meters

day_of_year = Date.today.yday

### Set Weather Variables

temp_low_c = 33.8
temp_high_c = 23.1
temp_avg_c = (temp_low_c + temp_high_c) / 2

temp_low_k = Evapotranspiration::Conversion.celsius_to_kelvin(temp_low_c)
temp_high_k = Evapotranspiration::Conversion.celsius_to_kelvin(temp_high_c)
temp_avg_k = Evapotranspiration::Conversion.celsius_to_kelvin(temp_avg_c)

rh_mean = 47.1 # average relative humidity percent

# Use Evapotranspiration::Conversion.kph_to_mps to convert kph into mps
wind_speed_avg = 4.3 # Avg m/s

### Humidity (vapor pressure)

# Use Evapotranspiration::FAO.avp_from_rhmean for daily actual vapor pressure
svp_tmin = Evapotranspiration::FAO.svp_from_t(temp_low_c)
svp_tmax = Evapotranspiration::FAO.svp_from_t(temp_high_c)
svp_avg = (svp_tmax + svp_tmin) / 2

avp = Evapotranspiration::FAO.avp_from_rhmean(svp_tmin, svp_tmax, rh_mean)

# Use Evapotranspiration::FAO.delta_svp for slope of the saturation 
# vapor pressure curve
delta_svp = Evapotranspiration::FAO.delta_svp(temp_avg_c)

### Solar (shortwave) radiation

sol_dec = Evapotranspiration::FAO.sol_dec(day_of_year)
sha = Evapotranspiration::FAO.sunset_hour_angle(latitude_rad, sol_dec)
ird = Evapotranspiration::FAO.inv_rel_dist_earth_sun(day_of_year)
et_rad = Evapotranspiration::FAO.et_rad(latitude_rad, sol_dec, sha, ird)
cs_rad = Evapotranspiration::FAO.cs_rad(altitude, et_rad)
sol_rad = Evapotranspiration::FAO.sol_rad_from_t(et_rad, cs_rad, temp_low_c, 
  temp_high_c, false)

### Net incoming solar radiation

# Use Evapotranspiration::FAO.net_in_sol_rad
ni_sw_rad = Evapotranspiration::FAO.net_in_sol_rad(sol_rad)

### Net outgoing longwave radiation

# Use Evapotranspiration::FAO.net_out_lw_rad
no_lw_rad = Evapotranspiration::FAO.net_out_lw_rad(temp_low_k, temp_high_k, 
  sol_rad, cs_rad, avp)

### Net radiation

# Use Evapotranspiration::FAO.net_rad
net_rad = Evapotranspiration::FAO.net_rad(ni_sw_rad, no_lw_rad)

### Psychrometric constant

# Use Evapotranspiration::FAO.psy_const
atmos_pres = Evapotranspiration::FAO.atm_pressure(altitude)
psy = Evapotranspiration::FAO.psy_const(atmos_pres)

### Estimate reference evapotranspiration (ETo)

# Use Evapotranspiration::FAO.fao56_penman_monteith
ref_et = Evapotranspiration::FAO.fao56_penman_monteith(net_rad, temp_avg_k, 
  wind_speed_avg, svp_avg, avp, delta_svp, psy)
```