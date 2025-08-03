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