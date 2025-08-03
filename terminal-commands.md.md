```
% find . -maxdepth 1 -type d -name "md-production-*" -not -name "md-production-zips" -exec find {} -type f \; | wc -l
    3296
```

```
% for dir in ./md-production-*/; do
    [ -d "$dir" ] && echo "$dir: $(find "$dir" -maxdepth 1 -type f | wc -l) files"
done
./md-production-010224/:       85 files
./md-production-010225/:      158 files
./md-production-020124/:       81 files
./md-production-020325/:      189 files
./md-production-030124/:       49 files
./md-production-030325/:      144 files
./md-production-040124/:       72 files
./md-production-040125/:      396 files
./md-production-050124/:      147 files
./md-production-050125/:      735 files
./md-production-060225/:      232 files
./md-production-060324/:      175 files
./md-production-063025/:       98 files
./md-production-070124/:       29 files
./md-production-080123/:        6 files
./md-production-080124/:      119 files
./md-production-090123/:       40 files
./md-production-090324/:        6 files
./md-production-100123/:        4 files
./md-production-100124/:      152 files
./md-production-110123/:       11 files
./md-production-110124/:      140 files
./md-production-120224/:      141 files
./md-production-120423/:       87 files
./md-production-zips/:       23 files
```

```
 % find .  -name "FDA-*.csv" -type f | \
  sed 's/.*-\([^-]*\)\.csv$/\1/' | \
  sort | \
  uniq -c | \
  awk '{printf "%-10s %d\n", $2, $1}'
adae       4
adc19ef    4
adcevd     4
adds       2
adfacevd   4
adlb       2
admh       2
adsl       6
adsympt    4
adva       4
advs       2
ae         6
ce         6
cm         6
co         2
dd         4
di         4
dm         6
ds         6
dv         6
ec         6
eg         2
ex         6
face       6
faho       4
ho         4
ie         4
is         8
lb         6
mb         6
mh         6
mo         4
pe         4
pr         4
relrec     6
rp         2
se         6
suppae     6
suppce     4
suppcm     6
suppdm     6
suppds     6
suppdv     6
suppec     6
suppeg     2
suppex     6
suppface   6
suppho     4
suppie     4
suppis     6
supplb     6
suppmb     4
suppmh     4
suppmo     4
supppe     4
supppr     4
supprp     2
suppvs     6
suppxa     2
sv         6
ta         6
te         6
ti         6
ts         6
tv         6
vs         6
xa         2
```