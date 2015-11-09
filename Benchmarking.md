## AWS EC2

Total request time averaged over 20 trials. Tests run from `tuftswireless`. For proxy trials, one micro AWS EC2 instance running `Ubuntu 14.04` with ATS installed as a forward proxy and all default disk/RAM cache sizes and other settings. Timing was done using `cURL` built in timing capabilities.

### Text

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://www.lix.polytechnique.fr/Labo/Dale.Miller/ | 8671 | 0.276 | 0.267 | 0.258 |


### PDF

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://www.philosophy.ox.ac.uk/__data/assets/pdf_file/0016/37330/OxPhil_2014_E11.pdf | 8388965 | 9.012 | 3.320 | 3.895 |
| http://english.byu.edu/facultysyllabi/KLawrence/ONANIA.pdf | 239898 | 1.374 | 0.326 | 0.409 |

### Images

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://i.imgur.com/A2FUg9g.png | 300045 | 0.329 | 0.320 | 0.583 |
| http://ilovefreepizza.com/ming.jpg | 201917 | 0.425 | 0.412 | 0.628 | 

----------------------------------------------------------------------------------------------------------------
## Emulab

- Total request time averaged over 20 trials. Tests run from `tuftswireless`. 
- For proxy trials, one Emulab node running `Ubuntu 14.04` with ATS installed as a forward proxy. Default disk/RAM cache sizes and other settings.
- Timing was done on another Emulab node using `cURL`s built in timing capabilities.
- The nodes are emulated on physical machines owned by Emulab and connected by an emulated local area network (LAN).

### Text

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://www.lix.polytechnique.fr/Labo/Dale.Miller/ | 8671 | 0.309 | 0.280 | 0.281 |


### PDF

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://www.philosophy.ox.ac.uk/__data/assets/pdf_file/0016/37330/OxPhil_2014_E11.pdf | 8388965 | 5.062 | 3.974 | 4.548 |
| http://english.byu.edu/facultysyllabi/KLawrence/ONANIA.pdf | 239898 | 0.184 | 0.176 | 0.014 |

### Images

| URI | Size (bytes) | Direct (s) | Proxy + no disk caching (s) | ATS default caching (s) |
|-----|------|--------|------------|-------------|
| http://i.imgur.com/A2FUg9g.png | 300045 | 0.147 | 0.099 | 0.014 |
| http://ilovefreepizza.com/ming.jpg | 201917 | 0.197 | 0.161 | 0.035 | 