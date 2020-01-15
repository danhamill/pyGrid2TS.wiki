```python
import pandas as pd
from glob import glob
import os
from datetime import datetime as dt
import subprocess
from joblib import Parallel, delayed
from time import time

def youCanQuoteMe(item):
    return "\"" + item + "\""

def get_albers():
    return '+proj=aea +lat_1=29.5 +lat_2=45.5 +lat_0=23 +lon_0=-96 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs'

def warp_me(i):
    gdalWarp = r"C:\Program Files\GDAL\gdalwarp.exe"
    src = i
    dst = i[:-4] + '_ppt_alb.tif'
    cmd = '-of GTiff -t_srs "+proj=aea +lat_1=29.5 +lat_2=45.5 +lat_0=23 +lon_0=-96 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs" -tr 4000 4000 -r bilinear -dstnodata -9999'
    fullCmd = ' '.join([youCanQuoteMe(gdalWarp), cmd, youCanQuoteMe(src), youCanQuoteMe(dst)])
    r = subprocess.Popen(fullCmd,shell=True, stdin=subprocess.PIPE, stdout=subprocess.PIPE)
    out,err = r.communicate()
    return out , dst


def translate_me(fpath, date, band):
    gdalTranslate = r"C:\Program Files\GDAL\gdal_translate.exe"
    src = fpath 
    root = os.path.split(fpath)[0]
    parts = os.path.split(fpath)[1].split('_')
    dst = root  + os.sep + 'ppt' + os.sep + '_'.join(['4km',parts[1] ,date]) + ".tif"
    b = "-b " + str(band+1)
    cmd = '-of GTiff -a_srs "+proj=longlat +ellps=GRS80 +datum=NAD83 +no_defs " -a_nodata -9999 -a_ullr -125.0208333 49.9375013 -66.4791667 24.0625006'
    fullCmd = ' '.join([youCanQuoteMe(gdalTranslate),b,  cmd, youCanQuoteMe(src), youCanQuoteMe(dst)])
    r = subprocess.Popen(fullCmd,shell=True, stdin=subprocess.PIPE, stdout=subprocess.PIPE)
    out,err = r.communicate()
    return out, dst     



def clip_me(fpath, shp):
    gdalWarp = r"C:\Program Files\GDAL\gdalwarp.exe"
    src = fpath
    root = r"C:\workspace\ririe\Frozen_Ground_Data\ppt"
    parts = os.path.split(fpath)[1]
    dst = root + os.sep + parts
    cmd = '-cutline ' + youCanQuoteMe(shp) +' -crop_to_cutline -dstalpha'
    fullCmd = ' '.join([youCanQuoteMe(gdalWarp), cmd, youCanQuoteMe(src), youCanQuoteMe(dst)])
    r = subprocess.Popen(fullCmd,shell=True, stdin=subprocess.PIPE, stdout=subprocess.PIPE)
    out,err = r.communicate()
    return out , dst
    

def main(df, shp):
    
    for i in df.iloc[0:-1].iterrows():
        fpath = i[1].fpath
        year = i[1].year
        print('Now working on Calender Year {0} file {1}'.format( year, fpath))
        drange = pd.date_range(dt(year, 1,1), dt(year,12,31))
        
        start = time()
        
        print("!!!!!!!!!Now translating rasters for" , year)
        w = Parallel(n_jobs=-2)(delayed (translate_me)(fpath, date.strftime(format="%Y_%m_%d"), band) for band, date in enumerate(drange))
        out, dsts =zip(*w)
    
    
        print("!!!!!!!!!Now Warping rasters for" , year)
        w = Parallel(n_jobs=-2)(delayed (warp_me)(dst) for dst in dsts)
        out, dsts =zip(*w)
        end = time()
        
        
        
        print('!!!!!!!!Now Clipping Rasters for', year)
        w = Parallel(n_jobs=-1)(delayed(clip_me)(dst, shp) for dst in dsts)
        out, dsts =zip(*w)
        
        print('Elapsed time for calender year {0}: {1:.3f} seconds'.format(year, end- start))
            

if __name__ == '__main__':

    files = glob(r"C:\workspace\ririe\data_precip\*.nc")
    years = [os.path.basename(i).split('.')[0].split('_')[-1] for i in files[:-1]]
    
    df = pd.DataFrame({'fpath':files[:-1],'year':years})
    df['year'] = df['year'].astype(int)
    shp = r"E:\ririe\shp\frozen_ground_extent.shp"
    
    main(df, shp)
```
