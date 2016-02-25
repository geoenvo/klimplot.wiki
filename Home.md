Untuk mengkonversi dari format csv ke tiff, perlu dibuat suatu/rangkaian script python. Di sini GEO membuat serangkaian script yang dapat digunakan mulai dari konversi sampai dengan publish peta ke Geoserver/Geonode. Program tersebut dinamakan Klimplot. 

Klimplot akan mengkonversi file berbentuk csv dengan format seperti di bawah ini:

> 95.05,-10.9,47.791
> 95.05,-10.85,48.817
> 95.05,-10.8,49.885
> 95.05,-10.75,50.995
> 95.05,-10.7,52.145
> 95.05,-10.65,53.337
> 95.05,-10.6,54.571
> 95.05,-10.55,55.847
> 95.05,-10.5,57.164
> 95.05,-10.45,58.541
> 95.05,-10.4,59.988
> …
> …

Menjadi Format tiff yang sudah diclip se-Indonesia dan terinterpolasi.
Alur dari proses konversi tersebut adalah sbb:

