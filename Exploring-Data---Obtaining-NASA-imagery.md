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