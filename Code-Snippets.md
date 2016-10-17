
# Anaconda markdown

Generate a markdown description from the README using:

```bash
pandoc --from=rst --to=markdown --output=README.md README.rst
```

Here are the badges in markdown format:

```
[![PyPI](https://img.shields.io/pypi/v/holoviews.svg)](https://pypi.python.org/pypi/holoviews)
[![Conda](https://anaconda.org/ioam/holoviews/badges/installer/conda.svg)](https://anaconda.org/ioam/holoviews)
[![Downloads](https://anaconda.org/ioam/holoviews/badges/downloads.svg)](https://anaconda.org/ioam/holoviews)
[![BuildStatus](https://travis-ci.org/ioam/holoviews.svg?branch=master)](https://travis-ci.org/ioam/holoviews)
[![holoviewsDocs](http://buildbot.holoviews.org:8010/png?builder=website)](http://buildbot.holoviews.org:8010/waterfall)
[![Coveralls](https://img.shields.io/coveralls/ioam/holoviews.svg)](https://coveralls.io/r/ioam/holoviews)
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/ioam/holoviews?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
[![MyBinder](http://mybinder.org/badge.svg)](http://mybinder.org/repo/ioam/holoviews-contrib)
```

# Favicon

A circular crop (807x807) of this:

```python
%%output size=200
%%opts Contours (color='w' linewidth=5)
data = np.load('mandelbrot.npy')
operation.contours(Image(data), levels=[0.1])
```

Passed through [this website](http://realfavicongenerator.net/) then use the ``.ico`` file.

# Exploring Data Obtaining NASA imagery and Weather Data

The script below will load the NASA satellite wind speed imagery of Hurricane Katrina that was used in the Exploring Data Tutorial.

```python
try:
    from urllib2 import urlopen, Request
except:
    from urllib.request import urlopen, Request
import multiprocessing
from io import BytesIO
import numpy as np

frames = np.arange(1301,2001,50)

header = {'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8', 'User-Agent':'Mozilla/5.0'}

url="http://svs.gsfc.nasa.gov/vis/a030000/a030000/a030019/frames/1920x1080_16x9_30p/sandy_10m/1920_1080_FramesSandy10m{frame}.png"
url2="http://svs.gsfc.nasa.gov/vis/a030000/a030000/a030019/frames/1920x1080_16x9_30p/sandy_winds/1920_1080_Frames{frame}.png"
def load_image(frame):
    req1 = Request(url.format(frame=str(frame).zfill(4)), headers=header)
    req2 = Request(url2.format(frame=str(frame).zfill(4)), headers=header)
    arr = plt.imread(urlopen(req1))
    arr2 = plt.imread(urlopen(req2))
    return arr[200:900:2, 400:1200:2], arr2[200:900:2, 400:1200:2]

timestamps=[1351123200+i*16*60*60 for i in range(14)]
dates=md.date2num([dt.datetime.fromtimestamp(ts) for ts in timestamps])
pool = multiprocessing.Pool()
surface_data, nearsrfc_data = zip(*pool.map(load_image, frames))
surface_data = np.concatenate([arr[..., np.newaxis] for arr in surface_data], axis=3)
nearsrfc_data = np.concatenate([arr[..., np.newaxis] for arr in nearsrfc_data], axis=3)
np.savez_compressed('hurricane.npz', dates=dates, surface=surface_data, near_surface=nearsrfc_data)
```

and for the weather data of cities on the Eastern seaboard at the same time:

```python
vdims = [temp_dim, humidity, pressure, wind]
cities = ['New York', 'Washington DC', 'Santiago de Cuba']
main_cols = ['temp', 'humidity', 'pressure']

tables = HoloMap(kdims=['City', date_dim])
if live:
    def remap_keys(mapping):
        return [OrderedDict([('key', k), ('value', v)]) for k, v in mapping.iteritems()]
    for city, (ts, date) in product(cities, zip(timestamps, dates)):
        weather_url="http://api.openweathermap.org/data/2.5/history/city?q={city}&type=hour&start={start}&cnt=1"
        city_data = json.load(urlopen(weather_url.format(city=city.replace(' ','_'), start=ts)))
        for data in city_data.get('list', []):
            main_data = [data['main'].get(c, 0)-(271.15 if 'temp' in c else 0) for c in main_cols]
            wind_data = (data['wind'].get('speed', np.NaN) * 3.6,)
            tables[city, date] = ItemTable(zip(vdims, tuple(main_data)+wind_data))
    with open('weather.json', 'wb') as jsonf:
        json.dump(remap_keys(tables.table().data), jsonf)
```